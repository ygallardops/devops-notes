# Roles de Ansible para varias distribuciones Linux

Notas sobre cómo armé [`ansible-playbooks`](https://github.com/ygallardops/ansible-playbooks), mi laboratorio para preparar servidores Linux: paquetes base, hardening básico y Docker. Lo interesante no es cada tarea, sino cómo un mismo rol sirve para Debian, Red Hat, Amazon Linux, Arch, SUSE y Alpine.

## 1. Estructura

```text
site.yml                 # Dos plays: base (bootstrap, common, security) y Docker
roles/
├── bootstrap/           # Python en Alpine
├── common/              # Paquetes base, zona horaria UTC, upgrade opcional
├── security/            # Firewall, SSH y Fail2Ban
└── docker/              # Docker Engine, Compose y daemon.json
```

Cada rol separa tres cosas:

| Carpeta | Qué guarda | ¿Se sobrescribe desde el inventario? |
|---|---|---|
| `tasks/` | La lógica | No aplica |
| `vars/` | Datos que dependen del sistema: nombres de paquetes y servicios | No: `vars` tiene más prioridad que el inventario |
| `defaults/` | Lo que el usuario puede cambiar: puertos, usuarios, opciones | Sí |

## 2. Detenerse pronto si el sistema no está soportado

Antes de tocar nada, `common` y `docker` comprueban la familia del sistema:

```yaml
- name: Abort if OS is not supported by this role
  ansible.builtin.fail:
    msg: >
      El rol 'common' solo soporta sistemas operativos de familias:
      Debian, RedHat, Archlinux, Suse y Alpine.
      Detectado: {{ ansible_os_family }}.
  when: ansible_os_family not in ['Debian', 'RedHat', 'Archlinux', 'Suse', 'Alpine']
```

Así el error dice qué pasó, en vez de fallar a mitad de camino con un paquete que no existe.

## 3. Variables por sistema con `first_found`

Es el patrón central del repo. El rol busca el archivo de variables más específico que exista:

```yaml
- name: Load OS-specific variables
  ansible.builtin.include_vars:
    file: "{{ lookup('ansible.builtin.first_found', lookup_params) }}"
  vars:
    lookup_params:
      files:
        - "{{ ansible_distribution }}-{{ ansible_distribution_major_version }}.yml"
        - "{{ ansible_distribution }}.yml"
        - "{{ ansible_os_family }}.yml"
        - "default.yml"
      paths:
        - "{{ role_path }}/vars"
```

En el rol `docker`, por ejemplo:

```mermaid
graph TD
    A[Amazon Linux 2023] --> B{Amazon-2023.yml}
    B -->|existe| Z[Se carga]
    C[Ubuntu 24.04] --> D{Ubuntu-24.yml}
    D -->|no existe| E{Ubuntu.yml}
    E -->|existe| Z
    F[Rocky Linux 9] --> G{Rocky-9.yml / Rocky.yml}
    G -->|no existen| H{RedHat.yml}
    H -->|existe| Z
```

Con eso, la diferencia entre sistemas queda en datos y no en `when:` repartidos por todas las tareas. Por ejemplo, el mismo paso instala `vim` en Debian y `vim-enhanced` en Red Hat:

=== "Debian.yml"

    ```yaml
    common_cron_service: cron
    common_packages: [curl, git, htop, vim, iproute2, software-properties-common, ca-certificates, cron]
    ```

=== "RedHat.yml"

    ```yaml
    common_cron_service: crond
    common_packages: [curl, git, htop, vim-enhanced, iproute, ca-certificates, cronie]
    ```

=== "Amazon-2023.yml"

    ```yaml
    # AL2023 trae curl-minimal por defecto
    common_packages: [curl-minimal, git, htop, tar, unzip]
    ```

Donde el gestor de paquetes no tiene un módulo genérico equivalente (refrescar la caché, por ejemplo), sí hay una tarea por familia: `apt`, `dnf`, `pacman`, `zypper` y `apk`.

## 4. Repositorio de Docker firmado, sin `apt-key`

En Debian y Ubuntu, la clave GPG de Docker va a `/etc/apt/keyrings` y el repositorio la referencia con `signed-by`. `apt-key` está obsoleto porque confiaba en cualquier clave para cualquier repositorio.

```yaml
- name: Download Docker's official GPG key
  ansible.builtin.get_url:
    url: https://download.docker.com/linux/{{ docker_repo_distro }}/gpg
    dest: /etc/apt/keyrings/docker.asc
    mode: '0644'

- name: Add Docker repository (Signed)
  ansible.builtin.apt_repository:
    repo: >
      deb [arch={{ docker_arch }} signed-by=/etc/apt/keyrings/docker.asc]
      https://download.docker.com/linux/{{ docker_repo_distro }}
      {{ ansible_distribution_release }} stable
```

La arquitectura sale de los facts: `x86_64` se traduce a `amd64` y lo demás a `arm64`.

En Arch, SUSE y Alpine se usa el Docker de los repositorios de la distribución, y en Amazon Linux 2023 el paquete `docker` propio de Amazon (`docker_configure_repository: false`).

## 5. `daemon.json` con rotación de logs

```yaml
docker_daemon_options:
  storage-driver: "overlay2"
  log-driver: "json-file"
  log-opts:
    max-size: "10m"
    max-file: "3"
  exec-opts:
    - "native.cgroupdriver=systemd"
```

Sin `max-size`, el driver `json-file` deja crecer los logs de cada contenedor sin límite. El rol escribe el diccionario con `to_nice_json` y reinicia Docker por un handler solo si el archivo cambió.

## 6. SSH: validar antes de guardar

```yaml
- name: Configure SSH Daemon
  ansible.builtin.lineinfile:
    path: /etc/ssh/sshd_config
    regexp: "{{ item.regexp }}"
    line: "{{ item.line }}"
    validate: 'sshd -t -f %s'
```

`validate` prueba la configuración nueva con `sshd -t` antes de reemplazar el archivo. Si tiene un error, el archivo original queda intacto y no se reinicia un `sshd` roto.

## 7. Ejecución y CI

```bash
ansible-galaxy install -r collections/requirements.yml   # community.general y ansible.posix
ansible-playbook -i inventory.ini site.yml
ansible-playbook -i inventory.ini site.yml --tags docker # solo un rol: las tareas llevan tags por rol
```

Cada push a `main` ejecuta `ansible-lint site.yml` en GitHub Actions. El lint revisa estilo y buenas prácticas, pero no ejecuta los roles contra un servidor.
