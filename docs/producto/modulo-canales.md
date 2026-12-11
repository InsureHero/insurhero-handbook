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

## Facturación del canal (plan comercial y vista Billing)

Cada canal puede tener un **plan de facturación** con InsureHero: cuánto cobra la plataforma por el procesamiento y con qué mínimo mensual. Hay dos pantallas:

| Pantalla | Ruta | Quién la ve | Para qué |
|----------|------|-------------|----------|
| **Configuración → Facturación** | `/settings/billing` | Solo `SUPER_ADMIN` (verificado en servidor y por RLS; el resto recibe 403) | Definir el plan comercial del canal |
| **Facturación (Billing)** | `/billing` | Quien administra el canal (`can_modify_channel_settings`), en modo solo lectura | Ver consumo, proyección y plan del mes |

### Configuración → Facturación

- **Modelo de cobro** — Uno solo: `PERCENTAGE_OF_PREMIUM`.
- **Mínimo mensual por tramos** — Cada tramo guarda solo `valid_from` (primer día de mes); termina el día anterior al siguiente tramo, así que nunca se solapan. El estado (Programado, Vigente, Finalizado) se calcula por fecha. El **primer** tramo puede ser de una fecha pasada (acuerdo que ya rige); los siguientes deben empezar en un mes futuro y después del último, y no se editan ni se borran. Con "Aplicar mínimo" apagado, los tramos se conservan pero no se usan.
- **Ciclo y pago** — Día de emisión (1–28), plazo, método (`SEPA_TRANSFER`, `BANK_TRANSFER`, `CARD`), impuesto (`VAT_21`, `VAT_0`, `EXEMPT`) y **moneda**, elegida entre las monedas activas del canal (con una sola, queda preseleccionada). Si el canal no tiene monedas activas, el guardado se rechaza; una moneda que no sea activa del canal da 400.
- **Datos fiscales, alertas e historial** — Cinco alertas activables y un **historial de cambios** (autor, fecha, antes/después) escrito por triggers en `channel_billing_changes`, no por la aplicación.
- Un canal sin plan muestra valores por defecto; el primer guardado crea el plan. Guardar plan y tramo no es atómico (el tramo se valida antes de escribir).
- Desde la vista de InsureHero la barra de pestañas de settings está oculta: el `SUPER_ADMIN` entra a `/settings/billing` estando en el canal del partner.

### Vista Billing del partner

Entrada **Facturación** al final del menú del canal, con selector de los últimos 12 meses. Muestra resumen de costos, consumo y proyección (acumulado/diario, con la línea del mínimo), cómo se calcula la factura, desglose por producto, histórico de 6 meses por producto (con el ajuste al mínimo) y "Tu plan". Si el plan está en borrador o no existe, se indica que todavía no está activo.

Cómo se calcula cada número:

- **Comisión** — Parte de plataforma de cada orden en estado `emitted`: `platform_net_price` y, si está vacía, el margen `platform` de `pricing.total.markups_details`. Se agrupa por día (en la zona horaria del canal) y por producto (`packages`), en la moneda del plan. Hoy cada cuota de una orden en cuotas cuenta por separado.
- **Proyección** — Ritmo diario del mes a la fecha × días del mes (lineal).
- **Mínimo del mes** — El tramo vigente el primer día del mes. **Se factura** el mayor entre comisión (o proyección) y mínimo; la diferencia es el "ajuste al mínimo". Todo se calcula en céntimos enteros.
- El partner **no** ve datos fiscales, alertas internas (`alert_invoice_overdue_internal`) ni el historial, y no puede modificar nada. Facturas, saldos y PDFs no existen todavía.

### Detalle técnico

- **Tablas**: `channel_billing_plans` (solo `SUPER_ADMIN`), `channel_billing_minimum_tiers` (lectura para miembros del canal) y `channel_billing_changes`. Dinero en `numeric(14,2)`.
- **Funciones para el partner**: `channel_billing_partner_plan` (plan sin datos fiscales), `channel_billing_currency_code` (moneda del plan sin leer la tabla) y `channel_billing_usage` (consumo; `SECURITY DEFINER`, devuelve cero filas si quien llama no es miembro del canal ni `SUPER_ADMIN`).
- **Resumen diario de consumo**: la tabla `channel_billing_usage_daily` (canal, día, producto, moneda) la mantiene el trigger `orders_billing_usage_sync` sobre `orders`, así que leer el consumo no depende del volumen de órdenes. `channel_billing_usage` despacha: si el canal está en `channel_billing_usage_ready` lee el resumen (`channel_billing_usage_summary`); si no, agrega `orders` en vivo (`channel_billing_usage_live`). La comisión de una orden sale siempre de `billing_order_commission`.
- **Carga inicial automática**: la cola `channel_billing_usage_backfill_state` y el job de `pg_cron` `channel_billing_usage_backfill` (cada minuto, `channel_billing_usage_backfill_tick()`) reconstruyen 7 días por tick del canal pendiente; al llegar a hoy, el canal pasa a "listo". Es reanudable y un canal nuevo nace listo. Para reparar un rango: `channel_billing_usage_rebuild(canal, desde, hasta)` — necesario, por ejemplo, si cambia el `package_id` de un risk item ya emitido.
- **API**: routers tRPC `channelBilling` y `channelBillingOverview` (ver [tRPC API](../api-reference/trpc-api.md)). Si el cálculo del consumo se corta por `statement_timeout`, la vista muestra un aviso en lugar de fallar.

El arranque de un canal es el **Paso 0** en [Cómo crear un producto](./creacion-producto.md). Para un canal concreto documentado (Vidanta / landing), puedes seguir el enlace desde el sidebar a Integraciones.
