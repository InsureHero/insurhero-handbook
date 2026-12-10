# Módulo de Canales

Un **canal** en InsureHero es más que un “cliente” en el sentido comercial: es el **contenedor** donde vive tu operación en esa jurisdicción y en sus monedas. Agrupa productos, usuarios administrativos, integraciones y reglas como si fuera una franquicia digital dentro de la plataforma.

## Funcionalidades

- **Crear y administrar el canal** — Nombre, contacto, banderas de broker, estado (activo / inactivo) y definición de si el entorno es productivo o de pruebas según cómo lo uses en tu organización.
- **Fijar país de operación** — Es una decisión estructural: condiciona impuestos, textos legales y, en muchos casos, qué integraciones tienen sentido.
- **Elegir las monedas del canal** — Un canal vende en **una o varias monedas** (tabla `channel_currencies`), sin moneda base: todas valen lo mismo. Variantes, paquetes y productos eligen su moneda entre las activas del canal; la póliza y sus órdenes usan la moneda de su producto. Detalle: [Estructura jerárquica de productos](../arquitectura/estructura-jerarquica-productos.md).
- **Definir zona horaria (`timezone`)** — Valor **IANA** (p. ej. `America/Mexico_City`). El sistema lo usa para calcular **ventanas de tiempo en hora local** cuando hay reportes o skills que dependen del “día” del canal (p. ej. correo agregado de errores de emisión en combinación con cron). Detalle técnico: [Notificaciones, skills y Supabase Edge](../arquitectura/notificaciones-skills-supabase.md).
- **Configurar la marca del canal** — Logo, colores, fuentes, voz de marca, web pública y una galería de iconos e imágenes (tab **Brand** de configuración). Ver [Marca del canal](#marca-del-canal).
- **Exponer una API key propia** — Para que integraciones externas o canales de distribución identifiquen peticiones contra ese contexto sin mezclar tráfico con otro tenant.
- **Orquestar administradores del canal** — Quién puede configurar productos, quién ve reportes y quién opera reclamos **dentro** de ese canal, sin permisos cruzados involuntarios.
- **Configurar y consultar la facturación del partner** — Plan comercial del canal (solo `SUPER_ADMIN`) y vista **Facturación** de consumo y proyección para quien administra el canal. Ver [Facturación del canal](#facturación-del-canal).

## Características

- **Inmutabilidad del país** — Una vez creado el canal, cambiar el país no forma parte del diseño: obliga a **razonar bien** antes de crear y, si el negocio cambia, abrir un canal nuevo.
- **Monedas con reglas de consistencia** — El canal siempre tiene **al menos una moneda activa** (lo validan formulario y router, y un trigger rechaza la baja de la última). No se puede dar de baja una moneda con variantes, paquetes o productos activos en ella; la baja es lógica, así que pólizas y órdenes históricas siguen apuntando a esa moneda. No hay conversión al vender: cada precio se carga a mano en su moneda.
- **Tasas de cambio para reportería** — Cada risk item guarda al crearse (`risk_items.exchange_rates`, base USD) las tasas del día de USD, EUR y las monedas activas del canal. Solo sirven para reportes; no se convierte nada al vender. Detalle: [Risk item](../arquitectura/risk-item.md).
- **Hora local explícita** — Tener `timezone` bien configurado evita que los equipos interpreten mal los cortes de reportes o el momento en que un admin “debería” recibir un informe asociado a un skill.
- **Aislamiento lógico** — Coberturas, variantes, paquetes y productos cuelgan del `channel_id`; en la práctica, es la base del multi-tenant de negocio.
- **Base para canales de distribución especiales** — Algunos socios (por ejemplo un resort o un portal white-label) necesitan flujos y landings propios; el canal da el marco para que esas experiencias no pisen datos de otros.

## Marca del canal

La tab **Brand** de configuración (`/settings/brand`, justo después de **Channel**) guarda la identidad visual del socio. Tiene la misma regla de acceso que el resto de settings: privilegio `can_modify_channel_settings` en el canal (el `SUPER_ADMIN` pasa siempre); el servidor lo valida y responde 403 sin él.

| Campo | Columna en `channels` | Reglas |
|-------|-----------------------|--------|
| Logo | `brand_logo_path` | PNG, WEBP o SVG, hasta 2 MB. Se sube al guardar, bajo `{channel_id}/brand/` del bucket público `brand`. Al reemplazarlo o quitarlo se borra el archivo anterior |
| Color principal y secundario | `brand_primary_color`, `brand_secondary_color` | Hex `#RRGGBB` |
| Fuentes de títulos, subtítulos y cuerpo | `brand_title_font`, `brand_subtitle_font`, `brand_body_font` | Una familia de la lista fija de Google Fonts versionada en el repo |
| Voz de marca | `brand_voice` | Texto libre de hasta 2000 caracteres |
| Web pública | `brand_website_url` | URL `https://` |

Todos los campos son opcionales. Colores y fuentes **no** cambian los estilos del backoffice: hoy solo se guardan. Guardar las tabs Channel o AI Agent no toca la marca.

**Iconos e imágenes.** Debajo del formulario, una galería con acciones propias (no depende de Guardar) guarda assets en la tabla `channel_brand_assets` (`kind` `icon` o `image`, `name` de 1 a 80 caracteres, `path` bajo `{channel_id}/brand/assets/`). Mismos límites que el logo, hasta **50 assets por canal**. Cada asset se puede renombrar, copiar su URL pública o quitar (lo borra también del bucket). La RLS deja ver los assets de los canales del admin y escribirlos solo con `can_modify_channel_settings`.

**Dónde se ve el logo:**

- **Menú lateral del backoffice** — Con logo, ocupa el lugar del de InsureHero (siempre en blanco), con “Powered by” y el logo de InsureHero debajo. Sin logo, si la imagen no carga o con el menú plegado, se ve el de InsureHero. Se actualiza al guardar, sin recargar.
- **Pantalla de selección de canales** (`/auth/channels`) — Cada canal es una caja con su logo sobre fondo blanco (o sus iniciales si no tiene) y su estado, el nombre y los primeros 8 caracteres del ID con un botón para copiarlo. Los canales activos van primero y los inactivos en una sección aparte, cada grupo en orden alfabético. Los canales se piden una sola vez (`channels.selectForPicker`, sin `api_key` ni claves del chatbot) y la búsqueda por nombre y los filtros de fecha de creación (desde / hasta) se resuelven en el navegador.

El selector de canal de la cabecera también ordena los canales alfabéticamente; para el `SUPER_ADMIN`, el canal InsureHero va primero.

## Facturación del canal

Dos pantallas cubren el plan comercial que InsureHero cobra al partner:

- **Configuración → Facturación** (`/settings/billing`) — Solo `SUPER_ADMIN` (privilegio `settings_billing`, verificado en servidor y por RLS). Define el plan del canal: modelo de cobro (hoy solo `PERCENTAGE_OF_PREMIUM`), mínimo mensual por tramos, estado del plan, ciclo y pago (día de emisión 1–28, plazo, método `SEPA_TRANSFER` / `BANK_TRANSFER` / `CARD`, impuesto `VAT_21` / `VAT_0` / `EXEMPT` y moneda, elegida entre las monedas activas del canal), datos fiscales y alertas activables. Cada cambio queda en un historial con autor, fecha y antes/después.
  - **Tramos del mínimo:** solo guardan su inicio (primer día de mes); terminan el día anterior al siguiente tramo, así que nunca se solapan. El primer tramo puede ser de una fecha pasada; los siguientes deben empezar en un mes futuro y no se editan ni se borran. Su estado (Programado, Vigente, Finalizado) se calcula por fecha.
- **Facturación** (`/billing`) — Entrada al final del menú del canal, de solo lectura, para quien administra el canal (misma puerta que configuración). Muestra resumen de costos, consumo y proyección del mes, cómo se calcula la factura, desglose por producto, histórico de 6 meses y el plan (sin datos fiscales ni alertas internas). Permite elegir entre los últimos 12 meses.
  - **Comisión** = parte de plataforma de cada orden `emitted` (`platform_net_price` o, si está vacío, el markup `platform` del pricing de la orden), en la moneda del plan y agrupada por día en la zona horaria del canal.
  - **Proyección** = ritmo diario del mes a la fecha × días del mes.
  - **Se factura** el mayor entre comisión (o proyección) y el mínimo vigente a primero de mes; la diferencia es el “ajuste al mínimo”.
  - Sin plan activo, la vista muestra que el plan todavía no está activo.

Facturas, saldos, envío de alertas y cobro quedan fuera de estas pantallas. Detalle técnico (tablas y routers): [tRPC API](../api-reference/trpc-api.md).

El arranque de un canal es el **Paso 0** en [Cómo crear un producto](./creacion-producto.md). Para un canal concreto documentado (Vidanta / landing), puedes seguir el enlace desde el sidebar a Integraciones.
