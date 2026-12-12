# Notas de infraestructura

[![Publicación](https://github.com/ygallardops/devops-notes/actions/workflows/deploy.yml/badge.svg)](https://github.com/ygallardops/devops-notes/actions/workflows/deploy.yml)
[![Licencia MIT](.github/badges/licencia-mit.svg)](LICENSE)
[![Material for MkDocs](.github/badges/material-for-mkdocs.svg)](https://squidfunk.github.io/mkdocs-material/)

> **Notas de estudio, no un entregable profesional.** Apuntes de infraestructura: algunos de mi trabajo en soporte y operación, otros de mis propios proyectos. Los mantengo en público como consulta personal.

**Leer en línea:** [notas.yersongallardo.com](https://notas.yersongallardo.com/), con buscador y modo oscuro.

## Qué hay aquí

| Tema | Nota |
| --- | --- |
| Azure · AKS | [Diagnóstico de pods](docs/azure/aks/troubleshooting-pods.md) |
| Automatización · Python y Bash | [ops-automation: snapshots de EC2 y verificación HTTP](docs/automatizacion/ops-automation.md) |
| Linux · Ansible | [Roles para varias distribuciones](docs/linux/ansible-roles-multidistro.md) |
| Web · GitHub Pages | [Subdominio propio con Cloudflare](docs/web/github-pages-dominio-propio.md) |

Por ahora es solo eso. Prefiero listar lo que existe antes que anunciar secciones vacías.

## Verlo en local

```bash
git clone https://github.com/ygallardops/devops-notes.git
cd devops-notes
pip install -r requirements.txt
mkdocs serve
```

El sitio queda en `http://127.0.0.1:8000` y se recarga al editar cualquier archivo de `docs/`.

## Publicación

Cada push a `main` ejecuta [`deploy.yml`](.github/workflows/deploy.yml): instala las dependencias, construye el sitio con MkDocs y lo publica en GitHub Pages, en el subdominio `notas.yersongallardo.com`.

## Autor

Yerson Gallardo. Más proyectos y casos de estudio en [yersongallardo.com](https://yersongallardo.com/).

## Licencia

[MIT](LICENSE)
