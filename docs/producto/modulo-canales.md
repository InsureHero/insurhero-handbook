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

## Facturación del canal (InsureHero → partner)

Cada canal tiene un **plan comercial** con el que InsureHero le factura el procesamiento del mes. Se trabaja en dos pantallas del dashboard:

| Pantalla | Ruta | Quién entra | Para qué |
|----------|------|-------------|----------|
| **Configuración → Facturación** | `/settings/billing` | Solo `SUPER_ADMIN` (servidor y RLS; cualquier otro recibe 403) | Definir el plan del canal, emitir facturas y marcarlas pagadas. |
| **Facturación** (Billing) | `/billing` | Quien administra el canal (misma puerta que Configuración) | Ver consumo, proyección, facturas y plan, en solo lectura (salvo sus alertas). |

En la vista InsureHero la barra de pestañas de settings está oculta: el `SUPER_ADMIN` entra a `/settings/billing` estando dentro de un canal de partner.

### Plan (Configuración → Facturación)

- **Modelo de cobro** — Uno solo: `PERCENTAGE_OF_PREMIUM`. La comisión de cada orden ya trae la parte de plataforma, así que no hay tarifa por producto en esta pantalla.
- **Mínimo mensual por tramos** — Cada tramo guarda solo `valid_from` (primer día de mes); termina el día antes del siguiente, así que nunca se solapan. El primer tramo de un canal puede ser de una fecha pasada (acuerdo que ya rige); los siguientes deben empezar en un mes futuro y después del último, y no se editan ni se borran. El estado (Programado, Vigente, Finalizado) se calcula por fecha. Con **"Aplicar mínimo"** apagado los tramos se conservan pero no se usan.
- **Estado del plan** — `DRAFT`, `ACTIVE` o `SUSPENDED`. Un canal sin plan ve el formulario con valores por defecto; el primer guardado lo crea.
- **Ciclo y pago** — Ciclo mensual, día de emisión 1–28, plazo de pago, método (`SEPA_TRANSFER`, `BANK_TRANSFER`, `CARD`), impuesto (`VAT_21`, `VAT_0`, `EXEMPT`) y **moneda**, elegida entre las monedas activas del canal (con una sola queda preseleccionada). Sin monedas activas el guardado se rechaza, y una moneda que no sea activa del canal da 400.
- **Emisor e impuestos** — Datos fiscales, país fiscal del cliente, tratamiento fiscal resultante (exportación de servicios, inversión del sujeto pasivo, IVA aplicado, exento), mención legal y retención en origen.
- **Alertas** — Cinco interruptores (80 % del mínimo, proyección por encima de un importe, factura próxima a vencer, factura vencida —interna— y dos meses bajo el mínimo). Aquí solo se activan o apagan; el importe de la alerta de proyección lo fija el partner. Hoy las alertas **se configuran y guardan, pero no se envían**: el job que las evalúa queda pendiente.
- **Historial de cambios** — Cada cambio de configuración deja una fila con autor, fecha y antes/después (`channel_billing_changes`, escrita por triggers).
- **Facturas** — El `SUPER_ADMIN` emite a mano la factura de un **mes cerrado** (en la zona horaria del canal, con plan activo, una por mes) y la marca pagada o no pagada. No hay emisión automática por cron.

El dinero se guarda como `numeric(14,2)`. Guardar plan y tramo no es atómico: el tramo se valida antes de escribir, pero si falla, el plan ya quedó guardado.

### Vista Billing del partner

Selector de los últimos 12 meses y estos bloques: resumen de costos (con variación contra el mes anterior y rango probable de la factura), consumo y proyección (acumulado/diario, con la línea del mínimo), cómo se calcula la factura, desglose por producto, histórico de 12 meses (por producto o total, con el ajuste al mínimo), tabla resumen por mes, facturas y saldo, y "Tu plan". Permite **exportar a XLSX** (estado de cuenta y desglose por producto), descargar el **PDF** de cada factura y **configurar alertas** (lista de alertas activas e importe de la alerta de proyección).

Cómo sale cada número:

- **Comisión** — Parte de plataforma de cada orden `emitted`: columna `platform_net_price` y, si está vacía, el margen `platform` de `pricing.total.markups_details`. Agrupada por día en la zona horaria del canal y por producto (`packages`). Hoy cada cuota de una orden en cuotas cuenta como una orden.
- **Proyección** — Ritmo diario del mes a la fecha × días del mes (lineal). El rango probable usa la desviación típica del ritmo diario y nunca baja de lo ya consumido.
- **Mínimo del mes** — El tramo vigente a primero de mes. **Se factura** el mayor entre comisión (o proyección, en el mes abierto) y mínimo; la diferencia es el **ajuste al mínimo**.
- **Facturas y saldo** — Numeración `IH-AAAA-NNNN`; importe y datos fiscales quedan congelados al emitir. El estado se deriva: pagada si hay `paid_at`, vencida si `due_date` es anterior a hoy, si no pendiente. El saldo usa `total - retención`.
- Con el plan en borrador o inexistente se muestra "Tu plan todavía no está activo". El partner nunca ve datos fiscales internos, el historial de cambios ni la alerta interna de factura vencida: lee el plan por la función `channel_billing_partner_plan`, no por la tabla.

### Detalle técnico del consumo

El cálculo entra por la función SQL `channel_billing_usage` (`SECURITY DEFINER`; si quien llama no es miembro del canal ni `SUPER_ADMIN`, devuelve cero filas). Si el canal ya está cargado lee el resumen diario `channel_billing_usage_daily` (canal-día-producto-moneda), que mantiene el trigger `orders_billing_usage_sync`; si no, agrega `orders` en vivo. La comisión de una orden sale siempre de `billing_order_commission`.

La carga inicial del resumen es automática: el job de `pg_cron` `channel_billing_usage_backfill` corre cada minuto y reconstruye por tramos de días el canal pendiente más antiguo, anotando errores en la cola `channel_billing_usage_backfill_state` y achicando el tramo cuando falla; un segundo job, `channel_billing_usage_backfill_watchdog`, cancela los ticks colgados. Los canales nuevos nacen listos. Para reparar un rango a mano existe `channel_billing_usage_rebuild(canal, desde, hasta)`; límite conocido: si cambia el `package_id` de un risk item ya emitido, el resumen no se entera.

Si aun así el cálculo se corta por `statement_timeout`, Billing muestra un aviso (con plan, facturas y saldo) en lugar de un error. Routers: `channelBilling` y `channelBillingOverview` en la [tRPC API](../api-reference/trpc-api.md).

El arranque de un canal es el **Paso 0** en [Cómo crear un producto](./creacion-producto.md). Para un canal concreto documentado (Vidanta / landing), puedes seguir el enlace desde el sidebar a Integraciones.
