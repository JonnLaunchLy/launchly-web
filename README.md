# Launchly · web

Web de Launchly, agencia que digitaliza pequeños negocios en Venezuela: página web, WhatsApp automatizado y presencia en Google.

**En producción:** https://launchly-ve.jonathanlopez1088.workers.dev/

## Con qué está hecha

- HTML, CSS y JavaScript sin framework ni paso de build (`index.html`, `styles.css`, `script.js`).
- Bolty, el asistente de la página, envía las respuestas del formulario a un escenario de Make.
- Alojada en Cloudflare Workers como sitio estático (`wrangler.jsonc`).

## Estructura

| Ruta | Qué es |
|---|---|
| `index.html` | Página principal |
| `privacidad.html` | Política de privacidad |
| `404.html` | Página de error |
| `assets/` | Logo, imágenes de Bolty e iconos (ver `assets/icons/README.md`) |
| `robots.txt`, `sitemap.xml` | SEO |

## Arrancarla en local

Basta con abrir `index.html` en el navegador. Para probarla igual que en Cloudflare:

```bash
npx wrangler dev
```

## Despliegue

```bash
npx wrangler deploy
```

Publica la carpeta raíz como sitio estático en el Worker `launchly-ve`. `.assetsignore` deja fuera los archivos que no deben publicarse, como este README.

> PENDIENTE: confirmar si se despliega con `wrangler deploy` o si Cloudflare lo construye solo al hacer push (en Cloudflare: Workers & Pages > launchly-ve > Settings > Build; si hay un repositorio de Git conectado, se despliega al hacer push).
