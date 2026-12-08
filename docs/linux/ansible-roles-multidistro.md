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

## 2. Alpine: Python antes que los facts

Ansible recoge los datos del servidor (facts) con el módulo `setup`, que necesita Python. Alpine no lo trae, así que el primer play desactiva esa recolección y el rol `bootstrap` la hace después de instalar Python:

```yaml
# site.yml
- name: Base Server Configuration
  hosts: all
  become: true
  gather_facts: false
  roles: [bootstrap, common, security]
```

```yaml
# roles/bootstrap/tasks/main.yml
- name: Install Python on Alpine if missing
  ansible.builtin.raw: >
    if [ ! -e /usr/bin/python3 ] && command -v apk >/dev/null 2>&1;
    then apk add --no-cache python3 && echo PYTHON_INSTALLED; fi
  register: bootstrap_python
  changed_when: "'PYTHON_INSTALLED' in bootstrap_python.stdout"

- name: Gather facts now that Python is available
  ansible.builtin.setup:
```

`raw` ejecuta el comando por SSH sin pasar por Python. Como todavía no hay facts, no se puede preguntar por `ansible_os_family`: el comando mismo decide si hay que instalar, buscando `apk`. En los demás sistemas no hace nada y no marca cambios.

!!! note "Primera versión"
    Antes, el rol filtraba con `when: ansible_os_family == 'Alpine'` y el play recogía los facts al inicio. En un Alpine sin Python fallaba antes de llegar a instalarlo.

## 3. Detenerse pronto si el sistema no está soportado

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

## 4. Variables por sistema con `first_found`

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
    # Sin curl: EL9 trae curl o curl-minimal, y pedir curl choca con curl-minimal.
    # htop viene de EPEL, que el rol activa antes de instalar.
    common_cron_service: crond
    common_packages: [git, htop, vim-enhanced, iproute, ca-certificates, cronie]
    ```

=== "Amazon-2023.yml"

    ```yaml
    # AL2023 trae curl-minimal por defecto
    common_packages: [curl-minimal, git, htop, tar, unzip]
    ```

Donde el gestor de paquetes no tiene un módulo genérico equivalente (refrescar la caché, por ejemplo), sí hay una tarea por familia: `apt`, `dnf`, `pacman`, `zypper` y `apk`.

## 5. Repositorio de Docker firmado, sin `apt-key`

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

## 6. `daemon.json` con rotación de logs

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

## 7. SSH: validar antes de guardar

```yaml
- name: Configure SSH Daemon
  ansible.builtin.lineinfile:
    path: /etc/ssh/sshd_config
    regexp: "{{ item.regexp }}"
    line: "{{ item.line }}"
    validate: 'sshd -t -f %s'
```

`validate` prueba la configuración nueva con `sshd -t` antes de reemplazar el archivo. Si tiene un error, el archivo original queda intacto y no se reinicia un `sshd` roto.

El puerto de SSH se abre siempre en el firewall, aunque no esté en la lista de puertos permitidos. Si se cambia `security_ssh_port` y el firewall no lo abre, el servidor queda sin acceso:

```yaml
security_firewall_ports: "{{ (security_allowed_ports + [security_ssh_port | int]) | unique }}"
```

## 8. Ejecución y CI

```bash
ansible-galaxy install -r collections/requirements.yml   # community.general y ansible.posix
ansible-playbook -i inventory.ini site.yml
ansible-playbook -i inventory.ini site.yml --tags docker # solo un rol: las tareas llevan tags por rol
```

Hay dos workflows en GitHub Actions:

- `lint.yml` ejecuta `ansible-lint site.yml`. Revisa estilo y buenas prácticas, pero no ejecuta nada.
- `test.yml` aplica los roles a contenedores de Alpine 3.20, Debian 12 y Rocky Linux 9, con la conexión `community.docker.docker`, y luego comprueba que haya Python, los paquetes base y Fail2Ban.

```yaml
- name: Run site.yml
  run: |
    ansible-playbook site.yml       -i "${{ matrix.name }},"       -c community.docker.docker -u root       -e ansible_become=false       --tags "${{ matrix.tags }}"
```

Los contenedores no arrancan systemd ni OpenRC, así que con `--tags` solo se ejecutan las tareas que no gestionan servicios: arranque, variables, caché e instalación de paquetes.

!!! success "Lo que encontró la primera ejecución"
    El lint pasaba, pero en Rocky 9 falló la instalación: `htop` no está en los repositorios base, sino en EPEL, y pedir `curl` chocaba con el `curl-minimal` que trae la imagen. Ninguno de los dos errores se ve sin ejecutar los roles.
