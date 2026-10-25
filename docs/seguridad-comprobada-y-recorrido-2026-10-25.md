# «Seguridad comprobada» y recorrido inmersivo (25-oct-2026)

MALLO entra en la segunda oleada del **kit «confianza y recorrido»**
(`Configuraciones_Equipos/VPS_Ubuntu_Hostinger/38-confianza-y-recorrido/`), el mismo trabajo de GPA, LHM Litigios y el
piloto (Cédula 360, Cartera360, PixelCV, Enki, Visores). Aquí va la **copia** del kit: no se edita en este repo.

## Qué se añadió

| Pieza | Dónde |
|---|---|
| Recorrido inmersivo: 9 capítulos (consulta con documentos, evaluación de la consulta, elección del agente, respaldo, búsqueda web, meta-análisis y ética, especialistas jurídicos, transparencia y exportación, API) en escenas, diapositivas y mapa, con «Seguridad comprobada» al final | `web/publico/conozca/` → **https://mallo.cedula360.tech/conozca/** (y en `mallollm.alexanderoviedofadul.dev/conozca/`) |
| Contenido (una sola fuente) | `web/conozca.json` (tuteo, como la app: «¿En qué puedo ayudarte hoy?») |
| Ilustración de la portada | `web/publico/conozca/img/mallo-640.webp`, el logo del repo (`assets/logo.jpg`) reducido: sin datos de nadie |
| Kit (motor, estilos, GSAP 3.15.0 local) | `web/publico/kit-confianza/` (`KIT_VERSION` 1.0.4, `SHA256SUMS`) |
| Fuente | `web/publico/conozca/fnt/` — Source Sans (OFL), la de Streamlit, en copia local |
| Entradas al recorrido | bajo el título («¿Primera vez aquí? Conoce MALLO…»), la barra lateral («📖 Recorrido y seguridad comprobada») y la «Guía de Uso» de la barra lateral |

### Marca (no hay manual)

MALLO no tiene manual de marca: los colores salen **del CSS en vivo** (el tema de `.streamlit/config.toml` en el VPS):
`primaryColor #FF6B6B`, `textColor #262730`, `secondaryBackgroundColor #F0F2F6`, fuente «sans serif» (Source Sans).
`#FF6B6B` sobre blanco da 2,8:1 (no llega a AA), así que el recorrido usa la paleta **invertida**: fondo `#262730`, panel
`#31333F`, texto `#F0F2F6` y acento `#FF6B6B` (5,4:1 sobre el fondo, 4,5:1 sobre el panel), texto oscuro sobre el acento.

### Cómo se sirve

Streamlit no admite HTML con scripts propios: el recorrido es un **estático que sirve Caddy** desde
`/var/www/MALLO/web/publico` (`/conozca/*` y `/kit-confianza/*`), con `/conozca` → 308 a `/conozca/` y una **CSP estricta
propia** (`defer`).

### Reglas

- 🔴 **Ninguna cifra a mano** en «Seguridad comprobada»: la sección lee `/salud-publica/publico.json` (de
  `mallo.cedula360.tech` en los dos dominios), que escribe cada noche `/root/scripts/salud-publica-ronda.sh` con solo lo
  publicable. Sin nada publicable, la sección no se pinta.
- La copia del kit (`web/publico/kit-confianza/`) **no se edita aquí**: se edita el kit en
  `Configuraciones_Equipos/VPS_Ubuntu_Hostinger/38-confianza-y-recorrido/` y se vuelve a sincronizar.
- Regenerar: `node <kit>/generar-conozca.mjs web/conozca.json` (`--comprobar` dice si está al día) y
  `bash <kit>/../scripts/sincronizar-kit.sh web/publico`.

## Medición antes y después (medidor del servidor y Familia 100)

| Herramienta | Antes (24-oct, 21:07) | Corrección | Después (21:48) |
|---|---|---|---|
| Mozilla Observatory | B (75/100, **sin CSP**) | CSP para la app Streamlit (como la de InversorIA: `'unsafe-inline'` y `'unsafe-eval'`), COOP y CORP | B+ (80): no se publica |
| securityheaders | A | ídem | A: no se publica |
| W3C | 0 errores | — | **0 errores y 0 avisos**: se publica |
| WAVE | 0 errores | — | **0**: se publica |
| websec-100 (`check-headers.sh`) | 5/8 (faltaban CSP, COOP y CORP) en los dos dominios | ídem | **8/8** en los dos |
| axe-core (e2e del recorrido) | — | — | 0 violaciones |

Hoy se publican **2 verificaciones** (W3C y WAVE). La CSP de la app se probó antes en una vista previa (la app del clon
tras un Caddy aislado con esa CSP: carga, barra lateral y expansores sin una sola violación) y después en producción.

## Cambios en Caddy (fuera del repositorio)

- `mallo.cedula360.tech` y `mallollm.alexanderoviedofadul.dev`: `import salud-publica mallo.cedula360.tech`,
  `/conozca/*` y `/kit-confianza/*` desde `web/publico` con su CSP estricta, **CSP para la app** (antes no tenía; con
  `frame-ancestors 'none'` en `mallollm`, como su `X-Frame-Options: DENY`) **fuera de la API** (`/v1/*`, `/health`,
  `/docs`, `/redoc`, `/openapi.json`: Swagger y ReDoc cargan de jsdelivr), COOP `same-origin` y CORP por tipo.
  ⚠️ Durante ~50 s (21:47:01-21:47:49) la CSP se aplicó también a `/docs` y Swagger no cargaba; se corrigió con el
  matcher `@mallo_csp_app`.
- `security.txt`: el proyecto no publica un correo propio → sigue `info@alexanderoviedofadul.dev`.
- Respaldos: `/root/backups/Caddyfile.pre-mallo-conozca-20261024-214701` y `…pre-mallo-csp-20261024-214749` (600).

## Además

- El enlace «GitHub» de la barra lateral apuntaba a `github.com/bladealex9848/MALLO`, el nombre **anterior** de la cuenta
  (queda libre tras el rename: riesgo de *repo-jacking*). Ahora va a `alexanderoviedofadul/MALLO`, con `rel="noopener"`.

## Despliegue de este cambio: sin el webhook

🔴 `webhook-mallo.js` (en `Configuraciones_Equipos/…/17-scripts-backend/`) reinicia MALLO con `pkill -f
"streamlit.*main.py"` y un `nohup streamlit run … --server.port=8501 &`, **en paralelo a `mallo.service`** (systemd,
`Restart=always`): el patrón «un servicio, dos orquestadores» de la regla del VPS (colisión de puerto y bucle de
reinicios). Para no dispararlo, este cambio se desplegó con el webhook detenido: `git pull` en `/var/www/MALLO` y
`systemctl restart mallo`; después se volvió a arrancar `webhook-mallo`. Arreglo propuesto (lo hace el coordinador, no
este repo): que `restartMalloService()` haga `systemctl restart mallo.service`.

## Pendiente

- CSP de Streamlit con `'unsafe-inline'` y `'unsafe-eval'` (Observatory B+ 80, securityheaders A): el `index.html` de
  Streamlit trae un `<script>` en línea y la librería inyecta estilos; quitarlo exige pruebas con cada función.
- `mallollm.alexanderoviedofadul.dev` responde `Access-Control-Allow-Origin: *` en todas sus rutas (también la app).
- El arreglo del webhook (arriba).
- IPv6/DNSSEC (internet.nl): cambios de DNS, decisión del operador.

## Pruebas

`<kit>/pruebas/e2e-conozca.mjs` en verde contra la vista previa (Caddy aislado en loopback con la CSP estricta en
`/conozca/`) y contra **producción**: arranque sin errores de consola ni de CSP, axe WCAG 2.2 A/AA con 0 violaciones
(estado final, índice, mapa, 390 px), teclado (D, →, M, I, Escape), «reducir movimiento», sin JavaScript, almacenamiento
bloqueado, 390/360/320 px sin desplazamiento horizontal y la sección con sus tarjetas. Las entradas nuevas se probaron en
una instancia de Streamlit del clon (título, barra lateral y Guía de Uso). `py_compile` de `main.py`. Revisión visual de
las capturas. Barrido de los dominios de Caddy: 0 desviaciones.
