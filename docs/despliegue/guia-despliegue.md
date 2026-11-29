# Guía de despliegue (opción A: servicios administrados)

> **Estado actual:** desplegado y operativo en https://closer.oscarbautista.tech (web) y https://closer-api.oscarbautista.tech/api/v1 (API). Plataforma por componente, URLs y verificación: [Despliegue · Producción](../04-modelo-c4/Despliegue-DiagramadeDespliegue.md).
>
> En esta guía, `<dominio>` es `oscarbautista.tech`, el subdominio de la web es `closer` y el de la API es `closer-api`.

Arquitectura en producción:

```
Usuario ─► Cloudflare (DNS · TLS · CDN)
             ├─► closer.oscarbautista.tech     ─► Vercel (web Next.js)
             └─► closer-api.oscarbautista.tech ─► Render (API NestJS, imagen Docker)
                                    ├─► Upstash (Redis: caché y límites)
                                    ├─► Supabase (PostgreSQL vía Supavisor + Auth)
                                    └─► Gemini (texto)
Navegador ─WSS─► Gemini Live (voz, con token efímero de la API)
```

Todo es gratuito, salvo el dominio (~US$10/año). **Ninguna clave se guarda en el repositorio**: cada una se pega directamente en el servicio que la usa.

Orden recomendado (cada paso usa datos del anterior):

| # | Servicio | Qué obtienes | Tiempo aprox. |
|---|---|---|---|
| 1 | Supabase | URL, claves, cadenas de conexión | 10 min |
| 2 | Google AI Studio | API key de Gemini | 3 min |
| 3 | Upstash | URL de Redis | 3 min |
| 4 | Render | API en `https://closer-api-<sufijo>.onrender.com` (la real es `closer-api-f17b`) | 15 min |
| 5 | GitHub (secretos) | Migraciones y despliegue automáticos | 5 min |
| 6 | Vercel | Web en `https://<proyecto>.vercel.app` | 10 min |
| 7 | Supabase Auth | Login con enlace por correo | 5 min |
| 8 | Dominio + Cloudflare | `closer.<dominio>` y `closer-api.<dominio>` con CDN | 20 min + propagación |

Anota los valores en un lugar privado (no en el repo) a medida que los obtienes.

---

## 1. Supabase (base de datos y login)

1. Entra a https://supabase.com → **New project**.
   - Nombre: `closer`. Región: **East US (North Virginia)**, la misma región que usará Render.
   - Genera una contraseña de base de datos y **guárdala**.
2. Cuando termine de crearse, anota:
   - **Project URL**: *Project Settings → Data API* (o *API*): `https://<ref>.supabase.co` → `SUPABASE_URL` y `NEXT_PUBLIC_SUPABASE_URL`.
   - **anon / publishable key**: *Project Settings → API Keys* → `NEXT_PUBLIC_SUPABASE_ANON_KEY` (es pública, va en el navegador).
   - **Legacy JWT secret**: *Project Settings → JWT Keys* → *Legacy JWT Secret* → `AUTH_JWT_SECRET`. La API valida los tokens con este secreto o, si el proyecto firma con claves asimétricas, con las claves públicas de `SUPABASE_URL`; las dos vías ya están implementadas.
3. Cadenas de conexión: botón **Connect** (arriba) → pestaña de cadenas de conexión:
   - **Transaction pooler** (puerto **6543**). Agrégale al final `?pgbouncer=true&connection_limit=5` → `DATABASE_URL`.
   - **Session pooler** (puerto **5432**) → `DIRECT_DATABASE_URL`. Se usa solo para las migraciones.
   - En ambas reemplaza `[YOUR-PASSWORD]` por la contraseña del paso 1.

> No uses la *Direct connection* para `DIRECT_DATABASE_URL`: es solo IPv6 y GitHub Actions no siempre la alcanza. El *Session pooler* funciona por IPv4.

## 2. Gemini (Google AI Studio)

1. Entra a https://aistudio.google.com → **Get API key** → **Create API key** (en un proyecto nuevo, separado del MVP).
2. Anota la clave → `GEMINI_API_KEY`.

## 3. Upstash (Redis)

1. Entra a https://upstash.com → **Create Database** (Redis).
   - Región: **us-east-1**. Plan gratuito.
2. En la página de la base, copia la URL de conexión con TLS: `rediss://default:<password>@<host>.upstash.io:6379` → `REDIS_URL` (con **rediss**, doble *s*).

> No ejecutes pruebas de carga contra producción: el plan gratuito de Upstash tiene un límite de comandos y se agotaría.

## 4. Render (API)

1. Entra a https://render.com e inicia sesión con **GitHub**. Autoriza el repositorio `closer-arquitectura`.
2. **New → Blueprint** → elige `closer-arquitectura`. Render lee `render.yaml` y propone el servicio `closer-api`.
3. Completa las variables que pide:

| Variable | Valor |
|---|---|
| `DATABASE_URL` | Transaction pooler + `?pgbouncer=true&connection_limit=5` (paso 1) |
| `DIRECT_DATABASE_URL` | Session pooler (paso 1) |
| `SUPABASE_URL` | `https://<ref>.supabase.co` |
| `AUTH_JWT_SECRET` | Legacy JWT secret |
| `REDIS_URL` | `rediss://…` de Upstash |
| `GEMINI_API_KEY` | Clave de Gemini |
| `CORS_ORIGINS` | Por ahora `https://closer.vercel.app` (se corrige en el paso 6 con la URL real de Vercel) |

4. **Apply**. La primera construcción tarda unos 5–10 minutos.
5. Copia el **Deploy Hook**: servicio `closer-api` → *Settings → Deploy Hook* → `RENDER_DEPLOY_HOOK_URL`.

La API todavía responderá con error en las rutas de datos porque la base está vacía. Las migraciones se aplican en el paso 5.

## 5. GitHub: secretos para migraciones y despliegue automático

En https://github.com/OscarCodev/closer-arquitectura → **Settings**:

1. **Environments → New environment** → nombre `production`.
2. Dentro de `production` → **Add environment secret**:
   - `PROD_DIRECT_DATABASE_URL` = Session pooler (la misma `DIRECT_DATABASE_URL`).
   - `RENDER_DEPLOY_HOOK_URL` = Deploy Hook de Render.
3. **Secrets and variables → Actions → Variables → New repository variable**:
   - `PROD_API_URL` = `https://closer-api.onrender.com/api/v1` (usa la URL real que muestra Render).
4. Ve a **Actions → CD → Run workflow** (rama `main`). El CD:
   - aplica las migraciones a Supabase (crea las tablas),
   - pide a Render que despliegue,
   - y prueba `GET /api/v1/health/ready` hasta que responda.

En Supabase → *Table Editor* verás las tablas **sin** la etiqueta *UNRESTRICTED*: la migración activa Row Level Security para que la API pública de Supabase no pueda leerlas (ADR-011). Todo el acceso pasa por el backend.

Comprueba en el navegador: `https://closer-api.onrender.com/api/v1/health/ready` debe mostrar `database` y `redis` en `up`. Swagger: `https://closer-api.onrender.com/api/docs`.

## 6. Vercel (web)

1. Entra a https://vercel.com e inicia sesión con **GitHub** → **Add New → Project** → importa `closer-arquitectura`.
2. **Root Directory**: `apps/web` (Vercel detecta Next.js y el monorepo).
3. **Environment Variables**:

| Variable | Valor |
|---|---|
| `NEXT_PUBLIC_API_URL` | `https://closer-api.onrender.com/api/v1` |
| `NEXT_PUBLIC_AUTH_MODE` | `supabase` |
| `NEXT_PUBLIC_VOICE_MODE` | `gemini` |
| `NEXT_PUBLIC_SUPABASE_URL` | `https://<ref>.supabase.co` |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | anon / publishable key |

4. **Deploy**. Al terminar, copia la URL (`https://<proyecto>.vercel.app`).
5. Vuelve a **Render → closer-api → Environment** y cambia `CORS_ORIGINS` por esa URL exacta (sin `/` final). Guarda; Render se reinicia solo.

## 7. Supabase Auth (login)

En Supabase → **Authentication**:

1. **URL Configuration**:
   - *Site URL*: `https://<proyecto>.vercel.app`
   - *Redirect URLs*: agrega `https://<proyecto>.vercel.app/auth/callback` y `http://localhost:3000/auth/callback`.
2. **Enlace por correo**: el login usa el **enlace mágico** de Supabase con las plantillas por defecto (no requiere SMTP propio). El enlace vuelve a `/auth/callback`, donde la web canjea el código por la sesión (flujo PKCE), así que debe abrirse **en el mismo navegador** en el que se pidió. La *Redirect URL* del punto 1 es obligatoria.
3. **Correo con Resend (SMTP)**: el envío incluido en Supabase solo permite unos 2 correos por hora y a veces no llega. Con Resend (gratis, 3000 correos/mes):
   1. Crea una cuenta en https://resend.com con tu correo. Sin dominio propio, Resend **solo envía a ese mismo correo** (sirve para probar). Para enviar a cualquier persona, verifica tu dominio en *Resend → Domains* (paso 8) y usa un remitente como `no-reply@<dominio>`.
   2. *Resend → API Keys → Create API Key* (permiso *Sending access*). Cópiala en tu archivo privado; es **SECRETA**.
   3. Supabase → *Authentication → Emails → SMTP Settings* → **Enable custom SMTP**:

      | Campo | Valor |
      |---|---|
      | Sender email | `onboarding@resend.dev` (o `no-reply@<dominio>` con dominio verificado) |
      | Sender name | `Closer` |
      | Host | `smtp.resend.com` |
      | Port | `465` |
      | Username | `resend` |
      | Password | la API key de Resend |

   4. *Authentication → Rate Limits* → sube *Rate limit for sending emails* (p. ej. 30 por hora).
   5. *Authentication → Emails → Templates → Magic Link* (con SMTP propio ya se puede editar):
      - Subject: `Tu enlace para entrar a Closer`
      - Body:
        ```html
        <h2>Entra a Closer</h2>
        <p>Haz clic en el botón para iniciar sesión. El enlace sirve una sola vez y vence en 1 hora.</p>
        <p><a href="{{ .ConfirmationURL }}" style="display:inline-block;padding:10px 18px;background:#2563eb;color:#fff;border-radius:6px;text-decoration:none">Iniciar sesión</a></p>
        <p>Ábrelo en el mismo navegador donde lo pediste. Si no fuiste tú, ignora este correo.</p>
        ```
      Repite en **Confirm signup** con el asunto `Confirma tu cuenta de Closer` (los usuarios nuevos reciben esta plantilla).

   Antes de presentar, entra una vez: la sesión queda guardada en el navegador y no gasta correos en vivo.

El acceso es **solo por enlace de correo** (sin Google ni otros proveedores OAuth).

Prueba: abre la URL de Vercel → **Iniciar sesión** → completa el onboarding → haz una práctica de voz (el navegador pedirá permiso de micrófono).

## 8. Dominio, DNS y CDN (Cloudflare)

Dominio usado: `oscarbautista.tech`, comprado en get.tech (Namify). Se usan dos subdominios para que la raíz quede libre: `closer` (web) y `closer-api` (API). Se usa guion y no un segundo nivel (`api.closer...`) porque el certificado gratuito de Cloudflare solo cubre `*.oscarbautista.tech`.

1. **Cloudflare → Add a domain** → `oscarbautista.tech`, plan **Free**. Cloudflare asigna dos *nameservers* (`clarissa.ns.cloudflare.com` y `marty.ns.cloudflare.com`).
2. **Namify → dominio → DNS → Nameservers** → reemplazar los de Namify (`ns1…ns4.dns.host`) por los dos de Cloudflare. Cuando el registro de `.tech` publica el cambio, Cloudflare marca la zona como **Activa**. Para comprobarlo: `nslookup -type=NS oscarbautista.tech`.
3. **Cloudflare → SSL/TLS → Overview** → modo **Full (strict)**.
4. **Vercel → Project → Settings → Domains → Add Existing** → `closer.oscarbautista.tech`.
5. **Render → closer-api → Settings → Custom Domains** → `closer-api.oscarbautista.tech`.
6. **Cloudflare → DNS → Records**:

| Tipo | Nombre | Destino | Proxy |
|---|---|---|---|
| CNAME | `closer` | el valor que indica Vercel (`<id>.vercel-dns-017.com` o `cname.vercel-dns.com`) | Activado (nube naranja) |
| CNAME | `closer-api` | `closer-api-f17b.onrender.com` | Activado (nube naranja) |

   Crear cada registro con la nube **gris** (*DNS only*), esperar a que Vercel muestre *Valid Configuration* y Render *Verified* con certificado emitido, y después activar la nube naranja.
7. Actualiza las URLs:
   - Vercel: `NEXT_PUBLIC_API_URL` = `https://closer-api.oscarbautista.tech/api/v1` → **Redeploy**. Vercel avisa que el prefijo `NEXT_PUBLIC_` expone el valor al navegador: es correcto, la URL de la API es pública.
   - Render: `CORS_ORIGINS` = `https://closer.oscarbautista.tech,https://closer-arquitectura.vercel.app`, guardando con **Save and deploy** (con *Save only* la API sigue con el valor anterior).
   - Supabase Auth: *Site URL* = `https://closer.oscarbautista.tech` y *Redirect URL* `https://closer.oscarbautista.tech/auth/callback`.
   - GitHub → *Settings → Secrets and variables → Actions → Variables* (del repositorio): `PROD_API_URL` = `https://closer-api.oscarbautista.tech/api/v1` y `PROD_WEB_URL` = `https://closer.oscarbautista.tech`.

Con el proxy de Cloudflare activo, los archivos estáticos (`/_next/static/*`, con caché de un año) se sirven desde la CDN: la segunda petición responde `cf-cache-status: HIT`.

## Antes de presentar

- Render gratuito se **duerme tras 15 minutos sin uso** y tarda unos 50 s en despertar. Abre https://closer-api.oscarbautista.tech/api/v1/health/ready unos minutos antes.
- Inicia sesión antes de la demo: la sesión queda guardada y no dependes del correo en vivo.
- Haz una práctica completa con voz real para confirmar micrófono, Gemini y evaluación.
- El repositorio es público; no hace falta compartirlo con la docente.

## Problemas frecuentes

| Síntoma | Causa probable | Solución |
|---|---|---|
| La web muestra "No hay conexión con el servidor" | `NEXT_PUBLIC_API_URL` incorrecta o API dormida | Revisa la variable y redeploy; abre `/health/ready` |
| Error de CORS en la consola del navegador | `CORS_ORIGINS` no coincide exactamente con la URL de la web | Ponla sin `/` final y con `https` |
| `/health/ready` muestra `database: down` | Contraseña o cadena del pooler incorrecta | Revisa `DATABASE_URL` (puerto 6543 y `pgbouncer=true`) |
| `/health/ready` muestra `redis: down` | URL de Upstash sin TLS | Debe empezar con `rediss://` |
| 401 en todas las rutas tras iniciar sesión | `AUTH_JWT_SECRET` o `SUPABASE_URL` incorrectos | Revisa ambos en Render |
| El enlace lleva a "No pudimos iniciar sesión" | Se abrió en otro navegador o app de correo, ya se usó o expiró | Pedir otro y abrirlo en el mismo navegador |
| El enlace lleva a la página de inicio sin sesión | Falta la *Redirect URL* `/auth/callback` en Supabase | Paso 7.1 |
| "Se enviaron demasiados correos" | Límite de correos (sin SMTP propio: ~2 por hora) | Configurar Resend (paso 7.3) o esperar |
| Resend no entrega a otros correos | Sin dominio verificado solo envía al correo de la cuenta | Verificar el dominio en Resend (paso 8) |
| La evaluación falla y los logs dicen `models/... is no longer available` (404) | Google retiró ese modelo para cuentas nuevas | Cambia `GEMINI_TEXT_MODEL` en Render al modelo que indica el mensaje (hoy `gemini-3.5-flash-lite`) |
| La voz no conecta | `GEMINI_API_KEY` inválida o modelo no disponible | Revisa la clave; el error aparece en los logs de Render |
