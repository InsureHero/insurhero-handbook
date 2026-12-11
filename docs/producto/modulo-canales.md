# Módulo de Canales

Un **canal** en InsureHero es más que un “cliente” en el sentido comercial: es el **contenedor** donde vive tu operación en esa jurisdicción y moneda. Agrupa productos, usuarios administrativos, integraciones y reglas como si fuera una franquicia digital dentro de la plataforma.

## Funcionalidades

- **Crear y administrar el canal** — Nombre, contacto, banderas de broker, estado (activo / inactivo) y definición de si el entorno es productivo o de pruebas según cómo lo uses en tu organización.
- **Fijar moneda y país de operación** — Son decisiones estructurales: condicionan precios, impuestos, textos legales y, en muchos casos, qué integraciones tienen sentido.
- **Definir zona horaria (`timezone`)** — Valor **IANA** (p. ej. `America/Mexico_City`). El sistema lo usa para calcular **ventanas de tiempo en hora local** cuando hay reportes o skills que dependen del “día” del canal (p. ej. correo agregado de errores de emisión en combinación con cron). Detalle técnico: [Notificaciones, skills y Supabase Edge](../arquitectura/notificaciones-skills-supabase.md).
- **Exponer una API key propia** — Para que integraciones externas o canales de distribución identifiquen peticiones contra ese contexto sin mezclar tráfico con otro tenant.
- **Orquestar administradores del canal** — Quién puede configurar productos, quién ve reportes y quién opera reclamos **dentro** de ese canal, sin permisos cruzados involuntarios.

## Características

- **Inmutabilidad de moneda y país** — Una vez creado el canal, cambiar país o moneda no forma parte del diseño: obliga a **razonar bien** antes de crear y, si el negocio cambia, abrir un canal nuevo. Eso evita corrupción silenciosa de históricos y contratos.
- **Hora local explícita** — Tener `timezone` bien configurado evita que los equipos interpreten mal los cortes de reportes o el momento en que un admin “debería” recibir un informe asociado a un skill.
- **Aislamiento lógico** — Coberturas, variantes, paquetes y productos cuelgan del `channel_id`; en la práctica, es la base del multi-tenant de negocio.
- **Base para canales de distribución especiales** — Algunos socios (por ejemplo un resort o un portal white-label) necesitan flujos y landings propios; el canal da el marco para que esas experiencias no pisen datos de otros.

## Facturación del canal (plan de InsureHero)

Cada canal puede tener un **plan comercial** que define cuánto cobra InsureHero al partner por el procesamiento de sus órdenes. Hay dos pantallas:

| Pantalla | Ruta | Quién la usa | Qué hace |
|----------|------|--------------|----------|
| Configuración → Facturación | `/settings/billing` | Solo `SUPER_ADMIN` (servidor + RLS; el resto recibe 403) | Define el plan, los mínimos, los datos fiscales, las alertas y emite facturas |
| Facturación (Billing) | `/billing` | Quien administra el canal (`can_modify_channel_settings`) | Vista de solo lectura del partner: consumo, proyección, facturas y plan |

### Configuración del plan (`/settings/billing`)

- **Modelo de cobro** — Uno solo: `PERCENTAGE_OF_PREMIUM`. Estado del plan `DRAFT`, `ACTIVE` o `SUSPENDED`; ciclo `MONTHLY`.
- **Ciclo y pago** — Día de emisión (1–28), plazo de pago, método (`SEPA_TRANSFER`, `BANK_TRANSFER`, `CARD`), impuesto (`VAT_21`, `VAT_0`, `EXEMPT`) y moneda. La moneda se elige entre las **monedas activas del canal** (con una sola, queda preseleccionada); sin monedas activas no se puede guardar.
- **Emisor e impuestos** — Datos fiscales, país fiscal del cliente (de él sale el tratamiento fiscal: exportación de servicios, inversión del sujeto pasivo, IVA aplicado o exento), mención legal y retención en origen.
- **Mínimo mensual por tramos** — Cada tramo guarda solo `valid_from` (primer día de mes); termina el día anterior al siguiente, así que nunca se solapan. El primer tramo puede ser pasado (acuerdo que ya rige); los siguientes deben empezar en un mes futuro y no se editan ni se borran. El estado (Programado, Vigente, Finalizado) se calcula por fecha. Con "Aplicar mínimo" apagado los tramos se conservan pero no se usan.
- **Alertas** — Cinco alertas activables. Hoy **se configuran y se guardan, pero no se envían**: el job que las evalúa queda pendiente (la tabla `channel_billing_alert_log` existe para deduplicar envíos).
- **Historial** — Cada cambio de plan o tramo queda en `channel_billing_changes` (autor, fecha, antes/después), escrito por triggers.
- **Facturas** — El `SUPER_ADMIN` emite a mano la factura de un **mes cerrado** (en la zona horaria del canal, con plan activo, una por mes) y la marca pagada o no pagada. No hay emisión automática por cron.

### Vista del partner (`/billing`)

Entrada **Facturación** al final del menú del canal. Muestra el resumen de costos, consumo y proyección del mes (con la línea del mínimo y el rango probable), cómo se calcula la factura, desglose por producto, histórico de 12 meses, tabla resumen por mes, facturas y saldo (pendiente, vencido, pagado en el año) y "Tu plan". Permite exportar a XLSX, descargar la factura en PDF y fijar el importe de la alerta de proyección. Si el plan no existe o está en borrador se muestra "Tu plan todavía no está activo". El partner **no** ve datos fiscales internos, ni el historial, ni alertas internas.

**Cómo se calcula:**

- **Comisión** — Parte de plataforma de cada orden `emitted`: `platform_net_price` o, si está vacío, el margen `platform` de `pricing.total.markups_details`. Se agrupa por día (zona horaria del canal) y por producto.
- **Proyección** — Ritmo diario del mes a la fecha × días del mes (lineal).
- **Se factura** el mayor entre la comisión (o la proyección, en el mes abierto) y el mínimo del tramo vigente a primero de mes; la diferencia es el **ajuste al mínimo**.
- **Facturas** — Numeración `IH-AAAA-NNNN` (secuencia global); importe y datos fiscales quedan congelados al emitir. El estado se deriva: pagada si tiene `paid_at`, vencida si `due_date` es anterior a hoy, pendiente en otro caso. IVA del 21 % solo con `VAT_21`.

### Detalle técnico

- **Tablas**: `channel_billing_plans`, `channel_billing_minimum_tiers`, `channel_billing_changes`, `channel_billing_invoices`, `channel_billing_alert_log`. La tabla del plan solo la lee el `SUPER_ADMIN`; el partner obtiene su plan (sin campos sensibles) con la función `channel_billing_partner_plan`.
- **Consumo**: la función `channel_billing_usage` (SECURITY DEFINER; devuelve cero filas si quien llama no es miembro del canal ni `SUPER_ADMIN`) lee del resumen diario `channel_billing_usage_daily`, mantenido por el trigger `orders_billing_usage_sync` sobre `orders`. Mientras un canal no está cargado en el resumen (`channel_billing_usage_ready`), agrega `orders` en vivo.
- **Carga inicial**: el job de `pg_cron` `channel_billing_usage_backfill` (cada minuto) rellena el resumen por tramos de días desde la cola `channel_billing_usage_backfill_state`, reduciendo el tramo si un intento no termina; `channel_billing_usage_backfill_watchdog` cancela ejecuciones colgadas. `channel_billing_usage_rebuild(canal, desde, hasta)` repara un rango a mano. Los canales nuevos nacen listos.
- **API**: routers tRPC `channelBilling` (solo `SUPER_ADMIN`) y `channelBillingOverview` (administradores del canal); ver [tRPC API](../api-reference/trpc-api.md). Si el cálculo del consumo excede el `statement_timeout`, la vista muestra un aviso en lugar de fallar.

El arranque de un canal es el **Paso 0** en [Cómo crear un producto](./creacion-producto.md). Para un canal concreto documentado (Vidanta / landing), puedes seguir el enlace desde el sidebar a Integraciones.
