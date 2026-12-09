# Autenticación y Autorización

InsureHero utiliza Supabase Auth para la gestión de autenticación y autorización.

## Flujo de Autenticación

### Autenticación de Usuarios

1. **Login**: Los usuarios se autentican a través de Supabase Auth por dos vías en `/auth/signin`:
   - **Email + contraseña** (`signInWithPassword`).
   - **"Sign in with Microsoft"** (Microsoft **Entra ID**, provider `azure` de Supabase), pensado para socios y mediadores de MAPFRE (control de seguridad RG010). Solo da acceso a quien ya es **admin activo**; no da de alta usuarios (ver [Login con Microsoft (Entra ID)](#login-con-microsoft-entra-id)).

   El social login con **Google sigue deshabilitado** por política de seguridad.
2. **Sesión**: Se mantiene una sesión JWT
3. **Middleware**: Next.js middleware valida la sesión en cada request

### Autenticación de API Externa (Shield API)

La API Shield utiliza un sistema de autenticación basado en tokens:

- **Authorization Header**: Token de API en el header `Authorization`
- **Validación**: Middleware valida el token antes de procesar requests
- **Blacklist**: Algunos endpoints están excluidos de autenticación (ej: `/api/shield/v1/auth`)

Referencia detallada (tokens por rama, namespaces, ejemplos): [Shield (API nativa)](../api-reference/shield/intro.md).

## Autorización

### Row Level Security (RLS)

Supabase RLS se utiliza para:

- Controlar acceso a nivel de fila en la base de datos
- Políticas basadas en roles de usuario
- Seguridad a nivel de base de datos

### Roles y Permisos

El sistema maneja diferentes roles:

- **Admin**: Acceso completo al sistema
- **Agent**: Acceso limitado a funcionalidades específicas
- **User**: Usuario final con acceso básico

### Privilegios granulares (por admin y canal)

Además del rol, cada administrador tiene un conjunto de **privilegios granulares** definidos **por canal**: se guardan como un JSONB en la columna **`admins_by_channels.privileges`**. Así, la misma persona puede tener capacidades distintas en cada canal al que pertenece.

Los privilegios son **flags booleanos** agrupados por dominio funcional del dashboard:

| Dominio | Ejemplos de privilegios |
|---------|-------------------------|
| Usuarios / grupos / agentes | `can_view_users`, `can_create_users`, `can_edit_users`, `can_view_agents`, `can_create_or_modify_agents` |
| Reclamos | `can_view_all_claims`, `can_create_claims`, `can_edit_claims` |
| Risk items | `can_view_risk_items`, `can_create_risk_items`, `can_edit_risk_items`, `can_view_events`, **`can_download_risk_items`** |
| Pólizas / paquetes | `can_view_policies`, `can_create_policies`, `can_edit_policies`, `can_view_packages` |
| Workflows / acciones | `can_view_workflows`, `can_create_workflows`, `can_edit_workflows`, `can_view_actions`, … |
| Plantillas de email | `can_view_emails_templates`, `can_create_emails_templates`, `can_edit_emails_templates` |
| Ajustes de canal / skills | `can_modify_channel_settings`, `can_create_or_modify_skills` |

Cómo se aplican:

- **Visibilidad de páginas**: un mapa privilegio→página (`pageAccessMap`) decide qué secciones del dashboard ve el admin; las que no tiene habilitadas se ocultan.
- **Acciones puntuales**: privilegios específicos gatean operaciones concretas. Por ejemplo, **`can_download_risk_items`** habilita la **exportación / descarga de risk items** en el backoffice.
- **Bypass de super-admin**: un **`SUPER_ADMIN`** salta la comprobación de privilegios (y de canal) — ve y puede todo, sin depender de la lista.
- Los privilegios del admin en sesión se cargan en el cliente (procedimiento tRPC `agents.selectAgentLoggedIn`) y se asignan desde la gestión de agentes/usuarios.

## Middleware

El middleware de Next.js maneja:

1. **Common Middleware**: Validaciones generales
2. **Supabase Middleware**: Validación de sesión Supabase
3. **Shield Auth Middleware**: Validación de tokens API
4. **CORS Middleware**: Configuración de CORS

## Endpoints de Autenticación

### Dashboard (Interno)

- Autenticación por **email + contraseña** o **Microsoft (Entra ID)**, gestionada por Supabase Auth.
- El proveedor **Google** está apagado en todos los ambientes.
- **`/auth/callback`**: canjea el `code` de Supabase (`exchangeCodeForSession`) para recovery de contraseña, invitaciones y login con Microsoft, y redirige a `next`.

### Login con Microsoft (Entra ID)

Flujo implementado en el dashboard (`components/auth/MicrosoftSignIn/`, `app/(auth)/auth/callback/route.ts`, `utils/authCallback.utils.ts`, `utils/activeAdmin.utils.ts`):

1. El botón **"Sign in with Microsoft"** de `/auth/signin` llama a `signInWithOAuth({ provider: "azure", options: { scopes: "email", redirectTo } })`, con `redirectTo` hacia `/auth/callback?provider=azure[&next=...]` (armado con `getDomainURL`).
2. El callback, cuando trae `provider=azure`, canjea el `code` y verifica que el usuario sea un **admin activo**: debe existir una fila en `admins` con su id y `deleted_at` nulo.
3. Si lo es, redirige a `next` (por defecto `/`). Si no, **cierra la sesión** y vuelve a `/auth/signin` con un código de error.

Códigos de error que muestra `/auth/signin` (parámetro `error`; solo se muestran códigos conocidos):

| Código | Cuándo |
|--------|--------|
| `entra_no_access` | El usuario de Microsoft no tiene fila en `admins` o está dado de baja (`deleted_at` no nulo). La sesión se cierra. |
| `entra_failed` | Microsoft devolvió `error` (p. ej. consentimiento denegado), falló el canje del `code` o la consulta a `admins`. Si ya había sesión, se cierra. |

Si el provider Azure no está activado en el proyecto Supabase, Supabase responde `provider is not enabled` y el botón muestra ese mensaje.

Notas:

- **Acceso por invitación**: Entra ID no crea admins. El usuario tiene que existir antes en `admins` (alta previa o invitación aceptada).
- **Validación de `next`**: el callback solo acepta rutas internas (`safeInternalPath`); un `next` externo o malformado (p. ej. `next=@evil.com`) se ignora y se redirige a `/`. Aplica a todos los flujos del callback.
- **Flujos sin `provider=azure`** (recovery, invitaciones): se canjea el `code` y se redirige a `next` aunque el canje falle, sin chequeo de admin.
- El login por contraseña sigue disponible también para usuarios MAPFRE.

#### Configuración por entorno

En local, `supabase/config.toml` declara `[auth.external.azure]` **apagado** (`enabled = false`). En cada entorno remoto la activación es operativa, fuera del código:

1. Registrar la app en Entra con Redirect URI `https://<project-ref>.supabase.co/auth/v1/callback` (plataforma Web).
2. En Supabase, **Authentication > Providers > Azure**: Client ID, Secret (el *Value* del secreto) y Tenant URL `https://login.microsoftonline.com/<tenant-id>`.
3. En **Authentication > URL Configuration**, agregar la URL de callback de la app (`/auth/callback`).

### Shield API (Externa)

- `/api/shield/v1/auth/authorize`: Autorización de clientes
- `/api/shield/ia/v1/auth/validator`: Validación de tokens
- `/api/shield/integrations/v1/auth/authorize`: Autorización de integraciones
