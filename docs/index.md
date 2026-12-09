# Notas de infraestructura

Apuntes de infraestructura: algunos los recopilé mientras trabajaba en soporte y operación, en primer y segundo nivel, sobre Azure, AWS y on-premises; otros salen de mis propios proyectos. Son notas de estudio y consulta personal, no una guía de referencia ni un entregable profesional.
{ .lead }

Hoy trabajo en la Unidad de Registros Médicos de un hospital de EsSalud, en Trujillo, Perú, en automatización y mejora de procesos documentales. Lo que hago ahora está en [yersongallardo.com](https://yersongallardo.com).

## Qué hay aquí

<div class="grid cards" markdown>

-   :material-kubernetes:{ .lg } **AKS y diagnóstico de Pods**

    <span class="badge">Azure</span>

    Flujo de diagnóstico y comandos para Pods en CrashLoopBackOff, Pending o ImagePullBackOff.

    [:octicons-arrow-right-24: Leer la nota](azure/aks/troubleshooting-pods.md)

-   :material-web:{ .lg } **GitHub Pages con dominio propio**

    <span class="badge">Web</span>

    Cómo pasé este sitio a un subdominio propio con Cloudflare: CNAME, DNS, certificado HTTPS y verificación.

    [:octicons-arrow-right-24: Leer la nota](web/github-pages-dominio-propio.md)

-   :material-ansible:{ .lg } **Roles de Ansible para varias distribuciones**

    <span class="badge">Linux</span>

    Cómo un mismo rol sirve para Debian, Red Hat, Amazon Linux, Arch, SUSE y Alpine: variables por sistema, repositorio de Docker firmado y SSH validado.

    [:octicons-arrow-right-24: Leer la nota](linux/ansible-roles-multidistro.md)

-   :material-language-python:{ .lg } **Automatización operativa en Python y Bash**

    <span class="badge">Automatización</span>

    Limpieza de snapshots de EC2 con tres frenos de seguridad, verificación HTTP y pruebas con mocks que no tocan AWS.

    [:octicons-arrow-right-24: Leer la nota](automatizacion/ops-automation.md)

-   :material-microsoft-windows:{ .lg } **Windows Update atascado**

    <span class="badge">Windows</span>

    Actualizaciones que nunca se descargaban por una política que dejó un debloat: diagnóstico, instalación manual filtrada y limpieza de la pantalla congelada.

    [:octicons-arrow-right-24: Leer la nota](windows/windows-update-atascado.md)

</div>

Poco más, por ahora. Prefiero dejarlo así antes que anunciar secciones que no existen.

## Otros repositorios

<div class="grid cards" markdown>

-   :material-github:{ .lg } **conoce-tu-enfermero-demo**

    Prototipo serverless desplegado, con CodeQL, OWASP ZAP, Dependabot y contrato OpenAPI.

    [:octicons-arrow-right-24: Ver en GitHub](https://github.com/ygallardops/conoce-tu-enfermero-demo)

-   :material-github:{ .lg } **ansible-playbooks**

    Playbooks de práctica para configuración de servidores Linux, Docker y hardening básico.

    [:octicons-arrow-right-24: Ver en GitHub](https://github.com/ygallardops/ansible-playbooks)

</div>
