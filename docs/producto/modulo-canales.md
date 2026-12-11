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

## Facturación del canal (plan comercial y Billing)

InsureHero cobra a cada canal por el procesamiento de sus órdenes. Esa relación comercial se gestiona en dos pantallas del dashboard:

| Pantalla | Ruta | Quién la ve | Para qué |
|----------|------|-------------|----------|
| **Configuración → Facturación** | `/settings/billing` | Solo `SUPER_ADMIN` (servidor y RLS; cualquier otro recibe 403) | Definir el plan comercial del canal y emitir / marcar facturas |
| **Facturación (Billing)** | `/billing` | Quien administra el canal (`can_modify_channel_settings`) | Ver consumo, proyección, facturas y plan, en solo lectura salvo las alertas |

### Plan comercial (`/settings/billing`)

- **Modelo de cobro** — Uno solo: `PERCENTAGE_OF_PREMIUM` (la comisión de plataforma de cada orden).
- **Mínimo mensual por tramos** — Cada tramo guarda solo `valid_from` (primer día de mes); termina el día anterior al siguiente tramo, así que nunca se solapan. El estado (Programado, Vigente, Finalizado) se calcula por fecha. El primer tramo de un canal puede ser de una fecha pasada; los siguientes deben empezar en un mes futuro y después del último, y no se editan ni se borran. Con "Aplicar mínimo" apagado los tramos se conservan pero no se usan.
- **Ciclo y pago** — Día de emisión (1–28), plazo, método (`SEPA_TRANSFER`, `BANK_TRANSFER`, `CARD`), impuesto (`VAT_21`, `VAT_0`, `EXEMPT`) y moneda, elegida entre las monedas activas del canal (si el canal no tiene ninguna, el guardado se rechaza).
- **Emisor e impuestos** — Datos fiscales, país fiscal del cliente (de él sale el tratamiento fiscal: exportación de servicios, inversión del sujeto pasivo, IVA aplicado o exento), mención legal y retención en origen.
- **Alertas** — Cinco alertas activables. Hoy solo se configuran y se guardan: el envío (correo / cola) aún no está implementado.
- **Historial de cambios** — Cada cambio de plan o tramo deja una fila en `channel_billing_changes` (autor, fecha, antes/después), escrita por triggers.
- **Facturas** — Un `SUPER_ADMIN` emite a mano la factura de un **mes cerrado** (en la zona horaria del canal, con plan activo, una por mes) y la marca pagada o no pagada. No hay emisión automática por cron. Numeración `IH-AAAA-NNNN` de una secuencia global; importe y datos fiscales quedan congelados al emitir.

Un canal sin plan muestra el formulario con valores por defecto; el primer guardado crea el plan. Los importes se guardan como `numeric(14,2)`.

### Vista Billing del partner (`/billing`)

Entrada **Facturación** al final del menú de canal. Muestra resumen de costos (con variación contra el mes anterior y rango probable de la factura), consumo y proyección del mes (acumulado / diario, con línea del mínimo), cómo se calcula la factura, desglose e histórico de 12 meses por producto, tabla resumen por mes, facturas y saldo (pendiente, vencido, pagado en el año; PDF por factura), exportación a XLSX y "Tu plan". El partner puede activar alertas y fijar el importe de la alerta de proyección; no ve datos fiscales internos, alertas internas ni el historial de cambios.

Cómo salen los números:

- **Comisión** — Parte de plataforma de cada orden en estado `emitted` (`platform_net_price` o, si está vacía, el margen `platform` de `pricing.total.markups_details`), agrupada por día en la zona horaria del canal y por producto.
- **Proyección** — Ritmo diario del mes a la fecha × días del mes (lineal).
- **Se factura** — El mayor entre comisión (o proyección, en el mes abierto) y el mínimo del tramo vigente el día 1; la diferencia es el "ajuste al mínimo".
- **Estado de factura** — Derivado: pagada si tiene `paid_at`, vencida si `due_date` ya pasó, si no pendiente. El saldo usa total menos retención.

Si el plan está en borrador o no existe, la vista muestra "Tu plan todavía no está activo".

### Base de datos y rendimiento

Todo vive en la migración `20261210201720_channel_billing.sql`:

- Tablas `channel_billing_plans`, `channel_billing_minimum_tiers`, `channel_billing_changes`, `channel_billing_invoices` y `channel_billing_alert_log`. El partner no lee la tabla del plan: usa la función `channel_billing_partner_plan`, que omite los campos sensibles.
- El consumo se lee con `channel_billing_usage` (`SECURITY DEFINER`; devuelve cero filas si quien llama no es miembro del canal ni `SUPER_ADMIN`). Si el canal ya está cargado lee el resumen diario `channel_billing_usage_daily`, que mantiene el trigger `orders_billing_usage_sync`; si no, agrega `orders` en vivo.
- La carga inicial del resumen la hace el job de **pg_cron** `channel_billing_usage_backfill` (cada minuto), que avanza por canal en tramos cada vez más pequeños si un intento no termina, y se repara solo. Un segundo job, `channel_billing_usage_backfill_watchdog`, cancela ejecuciones de más de 5 minutos. Los canales nuevos nacen ya cargados. `channel_billing_usage_rebuild(canal, desde, hasta)` recalcula un rango a mano.
- Si el cálculo en vivo supera el `statement_timeout`, Billing muestra un aviso de consumo no disponible en lugar de fallar (facturas y saldo se siguen mostrando).

Las facturas no se generan automáticamente ni hay prorrateos; las alertas se guardan pero todavía no se envían.

El arranque de un canal es el **Paso 0** en [Cómo crear un producto](./creacion-producto.md). Para un canal concreto documentado (Vidanta / landing), puedes seguir el enlace desde el sidebar a Integraciones.
