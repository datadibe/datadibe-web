# datadibe.com: web estática

Web de datadibe sin Webador: HTML y CSS, sin anuncios, sin cookies y sin coste de alojamiento (GitHub Pages).

## Estructura

```
index.html                     Página principal
aviso-legal/                   Aviso legal              -> /aviso-legal/
politica-de-privacidad/        Política de privacidad   -> /politica-de-privacidad/
politica-de-cookies/           Política de cookies      -> /politica-de-cookies/
gracias/                       Página tras enviar el formulario (no indexada)
404.html                       Página de error
css/styles.css                 Todos los estilos (colores de marca arriba, en :root)
fonts/                         Lato y Merriweather alojadas aquí (sin Google Fonts)
img/favicon.svg                Icono de la pestaña
img/logo.webp, img/logo.png    Logotipo (webp en la cabecera, png para redes sociales)
CNAME                          Dominio personalizado para GitHub Pages
robots.txt, sitemap.xml        Para Google
```

Las direcciones de las páginas legales son las mismas que en Webador, así que no se rompe ningún enlace.

## 1. Publicar en GitHub Pages

1. En GitHub, crea un repositorio público, por ejemplo `datadibe-web`.
2. Sube todo el contenido de esta carpeta a la raíz del repositorio, con `git` o con "Add file > Upload files" arrastrando los archivos y carpetas.
3. Entra en el repositorio, ve a **Settings > Pages** y configura:
   - Source: **Deploy from a branch**
   - Branch: **main** y carpeta **/ (root)**
4. En unos minutos la web estará en `https://TU_USUARIO.github.io/datadibe-web/`. Mientras el dominio no apunte a GitHub, puede que los estilos no carguen en esa dirección provisional, porque las rutas empiezan por `/`. Para revisarla antes del cambio, ábrela en local (ver abajo).

**Revisar en local:** en esta carpeta, ejecuta `python3 -m http.server 8000` y abre http://localhost:8000.

## 2. Apuntar el dominio a GitHub (DNS)

El dominio se gestiona donde lo compraste (a través de Google). Ahora mismo lo gestiona Squarespace Domains, porque Google Domains pasó a Squarespace en 2023. Entra en su panel de DNS.

**Haz una captura de los registros DNS actuales antes de tocar nada.**

**NO TOCAR:** registros **MX**, TXT de **SPF** (`v=spf1...`), **DKIM** (`google._domainkey`) ni **DMARC**. Son los del correo info@datadibe.com.

**Cambiar** solo los registros de la web, los que ahora apuntan a Webador:

| Tipo  | Nombre/host | Valor |
|-------|-------------|-------|
| A     | @           | 185.199.108.153 |
| A     | @           | 185.199.109.153 |
| A     | @           | 185.199.110.153 |
| A     | @           | 185.199.111.153 |
| AAAA  | @           | 2606:50c0:8000::153 |
| AAAA  | @           | 2606:50c0:8001::153 |
| AAAA  | @           | 2606:50c0:8002::153 |
| AAAA  | @           | 2606:50c0:8003::153 |
| CNAME | www         | TU_USUARIO.github.io |

Borra los A/AAAA/CNAME antiguos de `@` y `www` que apunten a Webador. Si hay alguna "redirección web" o "reenvío" configurado en el panel del dominio, desactívalo.

Después, en GitHub, ve a **Settings > Pages > Custom domain** y escribe `www.datadibe.com` (ya viene en el archivo CNAME). Cuando el certificado esté listo, marca **Enforce HTTPS**. Puede tardar desde minutos hasta 24 horas.

Recomendado: en **Settings (de tu cuenta) > Pages**, verifica el dominio `datadibe.com` para que nadie pueda usarlo en otro repositorio de GitHub. Se hace con un registro TXT.

## 3. Activar el formulario (FormSubmit)

El formulario envía los mensajes a info@datadibe.com a través de FormSubmit (gratis, sin cuenta).

1. Con la web ya en el dominio, envía un mensaje de prueba desde el formulario.
2. Llegará a info@datadibe.com un correo de FormSubmit para **activar** el formulario. Confírmalo.
3. A partir de ahí, cada mensaje llega al correo y el visitante ve la página `/gracias/`.

Opcional: FormSubmit te da una dirección cifrada (un código largo) para no dejar el correo visible en el código. Si la usas, cámbiala en el `action` del formulario de `index.html`.

## 4. Google Search Console

- Si verificaste la propiedad por **DNS** (TXT), no hay que hacer nada.
- Si la verificaste con una **etiqueta HTML** de Webador, esa verificación se perderá: verifícala de nuevo por DNS.
- Envía el sitemap: `https://www.datadibe.com/sitemap.xml`.

## 5. Dar de baja Webador

Solo cuando `www.datadibe.com` ya muestre la web nueva con candado (HTTPS) y hayas probado el formulario. Antes, comprueba que la baja en Webador no afecta al dominio: debería seguir sin cambios, porque el dominio está registrado fuera de Webador.

## Editar la web

- Textos: directamente en `index.html`; los textos legales, en el `index.html` de cada carpeta.
- Colores: variables al principio de `css/styles.css`.
- Cada cambio que subas a GitHub se publica solo en 1 o 2 minutos.
