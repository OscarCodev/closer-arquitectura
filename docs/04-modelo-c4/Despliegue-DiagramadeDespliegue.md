# Despliegue · Producción

Vista de despliegue del modelo C4: en qué plataforma corre cada contenedor del [nivel 2](Nivel2-DiagramadeContenedores.md) y cómo llegan las peticiones.

![Diagrama de despliegue de Closer en producción](../img/despliegue-produccion.png)

[Fuente SVG editable](../img/fuentes-svg/despliegue-produccion.svg)

## URLs públicas

| Qué | URL |
|---|---|
| Aplicación web | https://closer.oscarbautista.tech |
| API REST | https://closer-api.oscarbautista.tech/api/v1 |
| Swagger (OpenAPI) | https://closer-api.oscarbautista.tech/api/docs |
| Estado de la API (PostgreSQL y Redis) | https://closer-api.oscarbautista.tech/api/v1/health/ready |
| Repositorio | https://github.com/OscarCodev/closer-arquitectura |

Las URLs de las plataformas siguen activas como respaldo: `https://closer-arquitectura.vercel.app` (web) y `https://closer-api-f17b.onrender.com` (API).

## Plataforma por componente

| Componente | Plataforma y servicio | Plan | Configuración |
|---|---|---|---|
| Dominio | `oscarbautista.tech`, registrado en get.tech (Namify) | Pagado | Nameservers delegados a Cloudflare |
| DNS, TLS y CDN | Cloudflare | Free | Subdominios `closer` y `closer-api` con proxy activo; SSL *Full (strict)* |
| Aplicación web (Next.js) | Vercel | Hobby | Proyecto con *Root Directory* `apps/web`; dominio `closer.oscarbautista.tech` |
| API (NestJS) | Render, *Web Service* con imagen Docker (`apps/api/Dockerfile`) | Free | [`render.yaml`](../../render.yaml), región Virginia; dominio `closer-api.oscarbautista.tech` |
| PostgreSQL | Supabase (Supavisor como pool de conexiones) | Free | Migraciones de Prisma aplicadas por el CD |
| Autenticación | Supabase Auth, con enlace mágico por correo | Free | Redirección a `https://closer.oscarbautista.tech/auth/callback` |
| Caché y rate limit | Upstash Redis (TLS, `rediss://`) | Free | Compartido por todas las instancias de la API |
| IA de texto y voz | Google Gemini (AI Studio) | Gratuito con cuotas | Texto desde la API; voz por WSS directo desde el navegador con token efímero |
| CI/CD | GitHub Actions | Gratuito (repositorio público) | [`ci.yml`](../../.github/workflows/ci.yml) y [`cd.yml`](../../.github/workflows/cd.yml) |

## Recorrido de una petición

1. El navegador abre `closer.oscarbautista.tech`. Cloudflare resuelve el DNS, termina TLS y entrega los archivos estáticos desde su caché (`/_next/static/*`, un año). El resto lo pide a Vercel.
2. La web llama a la API en `closer-api.oscarbautista.tech/api/v1` con `Authorization: Bearer <JWT de Supabase>`. Cloudflare reenvía la petición a Render.
3. La API valida el JWT y el origen (CORS). Consulta Redis (Upstash) y PostgreSQL (Supabase) y, si hace falta, llama a Gemini para evaluar.
4. Para la práctica por voz, la API entrega un token efímero y el navegador abre el canal WSS directamente con Gemini Live.

## Variables de producción

Los secretos no están en el repositorio: cada uno se guarda en el servicio que lo usa.

| Dónde | Variable | Valor en producción |
|---|---|---|
| Vercel | `NEXT_PUBLIC_API_URL` | `https://closer-api.oscarbautista.tech/api/v1` |
| Render | `CORS_ORIGINS` | `https://closer.oscarbautista.tech,https://closer-arquitectura.vercel.app` |
| Render | `DATABASE_URL`, `DIRECT_DATABASE_URL`, `REDIS_URL`, `AUTH_JWT_SECRET`, `GEMINI_API_KEY`, `SUPABASE_URL` | Secretos |
| GitHub (variables del repositorio) | `PROD_API_URL` / `PROD_WEB_URL` | `https://closer-api.oscarbautista.tech/api/v1` / `https://closer.oscarbautista.tech` |
| GitHub (environment `production`) | `PROD_DIRECT_DATABASE_URL`, `RENDER_DEPLOY_HOOK_URL` | Secretos |

## Verificación (29 de noviembre de 2026)

| Comprobación | Resultado |
|---|---|
| `GET https://closer.oscarbautista.tech` | 200, `server: cloudflare` (pasa por el proxy) |
| Archivo de `/_next/static/` pedido dos veces | `cf-cache-status: MISS` y luego `HIT` (servido por la CDN) |
| `GET /api/v1/health/ready` | 200, `database: up` y `redis: up` |
| `GET /api/docs` | 200 (Swagger disponible) |
| CORS con `Origin: https://closer.oscarbautista.tech`, incluido el *preflight* | `access-control-allow-origin` con ese origen |
| URL de la API compilada en la web | `https://closer-api.oscarbautista.tech/api/v1` |

Para repetir las comprobaciones:

```bash
curl -sI https://closer.oscarbautista.tech | grep -iE "server|cf-ray"
curl -s https://closer-api.oscarbautista.tech/api/v1/health/ready
curl -s -o /dev/null -D - -H "Origin: https://closer.oscarbautista.tech" \
  https://closer-api.oscarbautista.tech/api/v1/health/live | grep -i access-control
```

## Escalabilidad en esta topología

En producción la web escala con la red de Vercel y la CDN de Cloudflare. La API corre en una instancia del plan gratuito de Render, que se duerme tras 15 minutos sin tráfico y tarda unos 50 s en despertar. Como la API no guarda estado (sesiones y límites viven en Redis, y los datos en PostgreSQL), se puede escalar subiendo el número de instancias en Render sin cambiar el código. La configuración con 3 réplicas detrás de nginx y PgBouncer, y las pruebas de 2,000 usuarios virtuales con k6, están en [ADR-009](../arquitectura/ADR-009-escalabilidad.md) y [pruebas de carga](../pruebas/pruebas-carga.md). Las pruebas de carga no se ejecutan contra producción para no agotar las cuotas gratuitas de Upstash y Gemini.

Procedimiento paso a paso: [guía de despliegue](../despliegue/guia-despliegue.md) · Pipeline: [CI/CD](../despliegue/ci-cd.md).

[Anterior: código](Nivel4-DiagramadeCodigo.md) · [Contenedores](Nivel2-DiagramadeContenedores.md)
