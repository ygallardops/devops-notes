# GitHub Pages en un subdominio propio con Cloudflare

Cómo pasé este mismo sitio de `ygallardops.github.io/devops-notes/` a `notas.yersongallardo.com`, en diciembre de 2026. El sitio es MkDocs Material, se publica con GitHub Actions y el DNS del dominio está en Cloudflare.

## 1. Punto de partida

- El workflow ejecuta `mkdocs gh-deploy --force`, que genera el sitio y lo sube a la rama `gh-pages`.
- GitHub Pages sirve esa rama ("Deploy from a branch").
- El dominio `yersongallardo.com` ya tenía sus nameservers en Cloudflare.

```bash
# Configuración actual de Pages del repo
gh api repos/ygallardops/devops-notes/pages
```

## 2. El orden importa

```mermaid
graph TD
    A[Cambios en el repo, sin subir] --> B[Registro CNAME en Cloudflare]
    B --> C{¿Resuelve a GitHub?}
    C -->|No| B
    C -->|Sí| D[Push: el despliegue registra el dominio]
    D --> E[GitHub emite el certificado]
    E --> F[Enforce HTTPS]
```

!!! warning "Primero el DNS, después el push"
    En cuanto Pages conoce el dominio propio, la URL `github.io` redirige a él. Si el subdominio todavía no existe en el DNS, esa redirección lleva a una dirección que no carga.

## 3. Cambios en el repo

**`docs/CNAME`**, con una sola línea:

```text
notas.yersongallardo.com
```

!!! failure "Sin este archivo, el dominio se pierde en cada despliegue"
    `gh-deploy --force` reemplaza todo el contenido de `gh-pages`. Si el dominio se configura solo desde Settings → Pages, el archivo `CNAME` que GitHub crea en esa rama desaparece en el siguiente push. MkDocs copia `docs/CNAME` al sitio generado, así que el dominio se vuelve a publicar cada vez.

**`mkdocs.yml`**, para que los enlaces canónicos y el mapa del sitio usen el dominio nuevo:

```yaml
site_url: https://notas.yersongallardo.com/
```

Antes de subir, conviene confirmar que el archivo llega al sitio generado:

```bash
mkdocs build --strict -d /tmp/site && cat /tmp/site/CNAME
```

## 4. Registro en Cloudflare

| Tipo | Nombre | Destino | Proxy |
|---|---|---|---|
| CNAME | `notas` | `ygallardops.github.io` | DNS only (nube gris) |

Con el proxy apagado, GitHub puede validar el dominio y emitir el certificado HTTPS por su cuenta.

Comprobación desde un resolvedor público:

```bash
curl -s "https://dns.google/resolve?name=notas.yersongallardo.com&type=A"
```

Debe devolver el CNAME a `ygallardops.github.io` y las IP de GitHub Pages (`185.199.108.153` a `185.199.111.153`).

## 5. Publicar y activar HTTPS

Después del push, el estado de Pages muestra el dominio y el certificado:

```bash
gh api repos/ygallardops/devops-notes/pages \
  --jq '"\(.status) cname=\(.cname) cert=\(.https_certificate.state)"'
```

El certificado pasó de `authorized` a `approved` en pocos minutos. Con `approved` ya se puede forzar HTTPS:

```bash
gh api -X PUT repos/ygallardops/devops-notes/pages -F https_enforced=true
```

## 6. Verificación

```bash
curl -sI https://notas.yersongallardo.com/ | head -1                    # 200
curl -sI http://notas.yersongallardo.com/ | grep -i location           # → https://notas…
curl -sI https://ygallardops.github.io/devops-notes/ | grep -i location # → https://notas…
```

Las tres respuestas confirman que el sitio carga por HTTPS, que HTTP redirige a HTTPS y que la URL vieja redirige al subdominio, así que los enlaces que ya estaban compartidos siguen funcionando.

Por último, actualicé la URL que muestra el repo en GitHub:

```bash
gh repo edit ygallardops/devops-notes --homepage https://notas.yersongallardo.com/
```

!!! info "Si después se activa el proxy de Cloudflare"
    Con la nube naranja, el modo SSL/TLS de Cloudflare debe estar en **Full**. En **Flexible**, Cloudflare pide la página a GitHub por HTTP, GitHub responde con una redirección a HTTPS y el navegador queda en un bucle. Este sitio sigue en DNS only, así que no lo he probado aquí.
