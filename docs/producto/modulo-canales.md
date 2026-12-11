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

## Facturación del canal

Cada canal puede tener un **plan comercial** con InsureHero: lo que la plataforma cobra al partner por el procesamiento del mes. Hay dos pantallas:

| Pantalla | Ruta | Quién la ve | Para qué |
|----------|------|-------------|----------|
| **Configuración → Facturación** | `/settings/billing` | Solo `SUPER_ADMIN` (privilegio de página `settings_billing`; el servidor responde 403 al resto) | Definir y editar el plan del canal |
| **Facturación** (Billing) | `/billing` | Quien administra el canal (misma puerta que Configuración, `can_modify_channel_settings`) | Ver consumo, proyección y plan, en solo lectura |

### Configuración → Facturación (InsureHero)

- **Modelo de cobro** — Uno solo: `PERCENTAGE_OF_PREMIUM`.
- **Mínimo mensual por tramos** — Cada tramo guarda solo `valid_from` (primer día de mes); termina el día anterior al siguiente tramo, así que nunca se solapan. El primer tramo de un canal puede ser de una fecha pasada (un acuerdo que ya rige); los siguientes deben empezar en un mes futuro y después del último, y no se editan ni se borran. El estado (Programado, Vigente, Finalizado) se calcula por fecha. Con "Aplicar mínimo" apagado los tramos se conservan pero no se usan.
- **Estado del plan, ciclo y pago** — Día de emisión (1–28), plazo, método (`SEPA_TRANSFER`, `BANK_TRANSFER`, `CARD`), impuesto (`VAT_21`, `VAT_0`, `EXEMPT`) y **moneda**, elegida entre las monedas activas del canal (con una sola, queda preseleccionada). Si el canal no tiene monedas activas, se avisa y el guardado se rechaza; una moneda que no sea activa del canal se rechaza en el servidor.
- **Datos fiscales y alertas** — Cinco alertas activables; aquí solo se encienden o apagan (no se envían).
- **Historial de cambios** — Cada cambio deja una fila con autor, fecha y antes/después, escrita por triggers de base de datos.

Un canal sin plan muestra el formulario con valores por defecto y el primer guardado lo crea. Guardar plan y nuevo tramo no es atómico: el tramo se valida antes de escribir, pero si su inserción falla el plan ya quedó guardado.

### Facturación (vista del partner)

Entrada **Facturación** al final del menú del canal, con selector de los últimos 12 meses. Muestra resumen de costos, consumo y proyección (acumulado / diario, con la línea del mínimo), cómo se calcula la factura, desglose por producto, histórico de 6 meses por producto y "Tu plan".

- **Comisión** — Parte de plataforma de cada orden en estado `emitted`: `platform_net_price` o, si está vacía, el margen `platform` de `pricing.total.markups_details`. Agrupada por día (en la zona horaria del canal) y por paquete, solo en la moneda del plan.
- **Proyección** — Ritmo diario del mes a la fecha × días del mes (lineal).
- **Mínimo del mes** — Tramo vigente a primero de mes. Se factura el mayor entre comisión (o proyección) y mínimo; la diferencia es el **ajuste al mínimo**.
- Con el plan en borrador o inexistente se muestra "Tu plan todavía no está activo". El partner no ve datos fiscales, alertas internas ni el historial de cambios, y no puede modificar nada.
- Si el cálculo del consumo supera el `statement_timeout` de la base, la pantalla muestra el plan con un aviso de consumo no disponible en lugar de fallar.

Facturas, saldos, vencidos, PDFs, exportaciones y envío de alertas **no existen todavía** en la plataforma.

### Detalle técnico

- **Tablas** — `channel_billing_plans` (un plan por canal, solo `SUPER_ADMIN` por RLS), `channel_billing_minimum_tiers` (los miembros del canal pueden leer los de su canal) y `channel_billing_changes` (historial, escrito por triggers).
- **Funciones SQL** — `channel_billing_partner_plan` (plan sin datos fiscales ni alertas internas, para el partner), `channel_billing_currency_code` (moneda del plan sin leer la tabla) y `channel_billing_usage` (consumo; devuelve cero filas a quien no es miembro del canal ni `SUPER_ADMIN`).
- **Resumen diario de consumo** — `channel_billing_usage` lee de la tabla `channel_billing_usage_daily` (canal, día, producto, moneda), mantenida por el trigger `orders_billing_usage_sync` sobre `orders`, cuando el canal está marcado como listo en `channel_billing_usage_ready`; si no, agrega `orders` en vivo. La comisión de cada orden sale de una única función, `billing_order_commission`.
- **Carga y reparación del resumen** (rol de servicio o `postgres`): `call public.channel_billing_usage_backfill('<channel_id>');` reconstruye el canal mes a mes y lo marca como listo; `channel_billing_usage_rebuild(canal, desde, hasta)` repara un rango. Hace falta repararlo si cambia el `package_id` de un risk item ya emitido, porque el trigger no lo detecta.
- **API** — Routers tRPC `channelBilling` y `channelBillingOverview` (ver [tRPC API](../api-reference/trpc-api.md)).

El arranque de un canal es el **Paso 0** en [Cómo crear un producto](./creacion-producto.md). Para un canal concreto documentado (Vidanta / landing), puedes seguir el enlace desde el sidebar a Integraciones.
