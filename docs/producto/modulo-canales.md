# Módulo de Canales

Un **canal** en InsureHero es más que un “cliente” en el sentido comercial: es el **contenedor** donde vive tu operación en esa jurisdicción y moneda. Agrupa productos, usuarios administrativos, integraciones y reglas como si fuera una franquicia digital dentro de la plataforma.

## Funcionalidades

- **Crear y administrar el canal** — Nombre, contacto, banderas de broker, estado (activo / inactivo) y definición de si el entorno es productivo o de pruebas según cómo lo uses en tu organización.
- **Fijar moneda y país de operación** — Son decisiones estructurales: condicionan precios, impuestos, textos legales y, en muchos casos, qué integraciones tienen sentido.
- **Definir zona horaria (`timezone`)** — Valor **IANA** (p. ej. `America/Mexico_City`). El sistema lo usa para calcular **ventanas de tiempo en hora local** cuando hay reportes o skills que dependen del “día” del canal (p. ej. correo agregado de errores de emisión en combinación con cron). Detalle técnico: [Notificaciones, skills y Supabase Edge](../arquitectura/notificaciones-skills-supabase.md).
- **Exponer una API key propia** — Para que integraciones externas o canales de distribución identifiquen peticiones contra ese contexto sin mezclar tráfico con otro tenant.
- **Orquestar administradores del canal** — Quién puede configurar productos, quién ve reportes y quién opera reclamos **dentro** de ese canal, sin permisos cruzados involuntarios.
- **Guardar la marca del socio** — Logo, colores, fuentes, voz de marca, web pública y una galería de iconos e imágenes, desde la tab **Brand** de settings (ver más abajo).

## Marca del canal (tab Brand)

En **Settings**, inmediatamente después de la tab **Channel**, la tab **Brand** (`/settings/brand`) guarda la identidad visual del socio. Tiene la misma regla de acceso que el resto de settings: privilegio **`can_modify_channel_settings`** en ese canal (un `SUPER_ADMIN` pasa siempre); sin él, la tab no aparece y la ruta muestra acceso denegado.

### Formulario de marca

Formulario con guardado propio; guardar la tab Channel o AI Agent **no** toca estos campos. Se guardan como columnas `brand_*` de `channels`, todas opcionales:

| Campo | Columna | Regla |
|-------|---------|-------|
| Logo | `brand_logo_path` | PNG, WEBP o SVG, hasta 2 MB. Ruta en el bucket `brand` bajo `{channel_id}/brand/`. |
| Color principal / secundario | `brand_primary_color`, `brand_secondary_color` | Hex `#RRGGBB` (selector de color y campo hex sincronizados). |
| Fuente de títulos / subtítulos / cuerpo | `brand_title_font`, `brand_subtitle_font`, `brand_body_font` | Familia de una lista fija de Google Fonts versionada en el repo. |
| Voz de marca | `brand_voice` | Texto libre de hasta 2000 caracteres (tono, temas a cuidar, qué decir y qué evitar). |
| Web pública | `brand_website_url` | URL que empieza con `https://`. |

- El logo se sube **al guardar** el formulario. Si la subida falla, no se guarda ningún campo. Si se reemplaza o se quita el logo, el archivo anterior se borra del bucket.
- Colores y fuentes son **solo datos**: hoy no cambian los estilos del backoffice ni de ninguna pantalla.

### Iconos e imágenes

Debajo del formulario, con acciones propias (no dependen de Guardar), hay una galería en dos grupos, **Iconos** e **Imágenes** (tabla `channel_brand_assets`, `kind` = `icon` | `image`):

- Se pueden subir varios archivos a la vez; mismos límites que el logo (2 MB; PNG, WEBP o SVG). Cada archivo se sube al elegirlo, bajo `{channel_id}/brand/assets/`, y toma como nombre el del archivo sin extensión.
- Cada asset tiene nombre editable (1 a 80 caracteres), botón para copiar su URL pública y botón de quitar con confirmación (lo borra de la galería y del bucket).
- Máximo **50 assets por canal** entre iconos e imágenes.
- RLS por `channel_id`: cada admin ve los assets de sus canales y los modifica solo con `can_modify_channel_settings`; `SUPER_ADMIN` ve y modifica todos.

### Dónde se ve la marca

- **Cabecera del backoffice**: si el canal tiene logo, ocupa el lugar del logo de InsureHero en el menú lateral, sobre una placa blanca, con “Powered by” y el logo de InsureHero en chico debajo. Sin logo (o si la imagen no carga) se ve el logo de InsureHero; con el menú plegado, el ícono de InsureHero. Al guardar la marca, la cabecera se actualiza sin recargar.
- **Pantalla de selección de canales**: cada caja muestra el logo del canal (o sus iniciales si no tiene).

## Pantalla de selección de canales

`/auth/channels` es la pantalla donde el admin elige en qué canal entrar:

- Hace **un solo pedido** de canales al entrar (`channels.selectForPicker`: solo `id`, `name`, `status`, `created_at` y `brand_logo_path` de los canales no borrados que el usuario puede ver, sin tope de cantidad). Búsqueda y filtros se resuelven en el navegador.
- **Búsqueda por nombre** mientras se escribe, por cualquier parte del nombre y sin distinguir mayúsculas ni acentos.
- Filtros opcionales de fecha de creación **desde** / **hasta**, botón **Limpiar** (visible solo con filtros cargados) y contador “Mostrando N de M canales”.
- Canales **activos primero** y, en una sección aparte, los inactivos; cada grupo en orden alfabético.
- Cada caja muestra logo o iniciales, estado, nombre y los primeros 8 caracteres del ID, con un botón que copia el ID completo.
- **Crear canal** (solo super admin), **Cerrar sesión** y el selector de modo claro / oscuro están en la barra superior.

El selector de canal de la cabecera también lista los canales en orden alfabético; para el super admin, el canal InsureHero queda primero.

## Características

- **Inmutabilidad de moneda y país** — Una vez creado el canal, cambiar país o moneda no forma parte del diseño: obliga a **razonar bien** antes de crear y, si el negocio cambia, abrir un canal nuevo. Eso evita corrupción silenciosa de históricos y contratos.
- **Hora local explícita** — Tener `timezone` bien configurado evita que los equipos interpreten mal los cortes de reportes o el momento en que un admin “debería” recibir un informe asociado a un skill.
- **Aislamiento lógico** — Coberturas, variantes, paquetes y productos cuelgan del `channel_id`; en la práctica, es la base del multi-tenant de negocio.
- **Base para canales de distribución especiales** — Algunos socios (por ejemplo un resort o un portal white-label) necesitan flujos y landings propios; el canal da el marco para que esas experiencias no pisen datos de otros.

El arranque de un canal es el **Paso 0** en [Cómo crear un producto](./creacion-producto.md). Para un canal concreto documentado (Vidanta / landing), puedes seguir el enlace desde el sidebar a Integraciones.
