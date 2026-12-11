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

Cada canal puede tener un **plan de facturación**: lo que InsureHero le cobra al partner por el procesamiento del mes. Hay dos pantallas:

| Pantalla | Ruta | Quién la ve | Qué permite |
|----------|------|-------------|-------------|
| **Configuración → Facturación** | `/settings/billing` | Solo `SUPER_ADMIN` (privilegio `settings_billing`; el servidor responde 403 a cualquier otro) | Definir el plan del canal, sus tramos de mínimo, datos fiscales, alertas y emitir / marcar facturas |
| **Facturación** (Billing) | `/billing` | Quien administra el canal (misma puerta que Configuración, privilegio `settings`) | Ver consumo, proyección, plan, facturas y saldo, en solo lectura salvo sus alertas |

### Configuración del plan (`SUPER_ADMIN`)

- **Modelo de cobro**: uno solo, `PERCENTAGE_OF_PREMIUM`.
- **Mínimo mensual por tramos**: cada tramo guarda solo `valid_from` (primer día de mes); termina el día anterior al siguiente tramo, así que nunca se solapan. El primer tramo de un canal puede empezar en el pasado (registra un acuerdo vigente); los siguientes deben empezar en un mes futuro, posterior al último, y no se editan ni se borran. El estado (*Programado*, *Vigente*, *Finalizado*) se calcula por fecha. Con **"Aplicar mínimo"** apagado los tramos se conservan pero no se usan.
- **Ciclo y pago**: día de emisión (1–28), plazo, método (`SEPA_TRANSFER`, `BANK_TRANSFER`, `CARD`), impuesto (`VAT_21`, `VAT_0`, `EXEMPT`) y moneda. La moneda se elige entre las **monedas activas del canal** (con una sola queda preseleccionada); si el canal no tiene ninguna, el guardado se rechaza.
- **Emisor e impuestos**: país fiscal del cliente, tratamiento fiscal resultante (exportación de servicios, inversión del sujeto pasivo, IVA aplicado o exento), mención legal y retención en origen.
- **Alertas**: cinco activables. La de "proyección supera" solo se activa aquí; el importe lo fija el partner desde Billing. Hoy las alertas se configuran y se guardan, pero **todavía no se envían**.
- **Historial**: cada cambio del plan o de los tramos deja una fila con autor, fecha y antes/después (tabla `channel_billing_changes`, escrita por triggers).
- Un canal sin plan muestra el formulario con valores por defecto; el primer guardado lo crea.

### Facturas

Las emite un `SUPER_ADMIN` **a mano** desde la configuración (no hay cron): una por mes **cerrado** en la zona horaria del canal, solo con el plan activo. La numeración es `IH-AAAA-NNNN` (secuencia global) y el importe y los datos fiscales quedan **congelados** al emitir. El estado se deriva: *pagada* si tiene fecha de pago, *vencida* si la fecha de vencimiento ya pasó, si no *pendiente*. El `SUPER_ADMIN` puede marcarla pagada o no pagada.

### Vista Billing del partner

Selector de los últimos 12 meses y bloques de resumen de costos, consumo y proyección (acumulado / diario, con línea del mínimo y rango probable), cómo se calcula la factura, desglose por producto, histórico de 12 meses (por producto o total) con el ajuste al mínimo, tabla resumen por mes, **facturas y saldo** (pendiente, vencido y pagado en el año; PDF y detalle por producto) y "Tu plan". Permite exportar a XLSX el estado de cuenta y el desglose por producto, y configurar sus alertas (incluido el importe de la alerta de proyección).

El partner ve el plan **sin datos fiscales ni alertas internas**, no ve el historial de cambios y no ve otros canales. Si el plan está en borrador o no existe, se muestra "Tu plan todavía no está activo".

**De dónde sale cada número**

- **Comisión**: la parte de plataforma de cada orden en estado `emitted` (columna `platform_net_price` o, si está vacía, el margen `platform` de `pricing.total.markups_details`), agrupada por día en la zona horaria del canal y por producto, en la moneda del plan.
- **Proyección**: ritmo diario del mes a la fecha × días del mes (lineal).
- **Se factura** el mayor entre comisión (o proyección, en el mes abierto) y el **mínimo** del tramo vigente a primero de mes; la diferencia es el "ajuste al mínimo".

**Cómo se calcula el consumo (técnico)** — La función SQL `channel_billing_usage` (`SECURITY DEFINER`; devuelve cero filas a quien no es miembro del canal ni `SUPER_ADMIN`) lee del resumen diario `channel_billing_usage_daily`, que mantiene el trigger `orders_billing_usage_sync` al insertar, cambiar estado, precio o moneda, o borrar órdenes. Así leer el consumo cuesta lo mismo con mil o con millones de órdenes. Mientras un canal no tiene el resumen cargado, agrega `orders` en vivo. La carga inicial es automática: el job de `pg_cron` `channel_billing_usage_backfill` procesa cada minuto 7 días del canal pendiente hasta ponerlo al día; un canal nuevo nace listo. Si el cálculo se corta por `statement_timeout`, la pantalla muestra un aviso en lugar de fallar.

:::note Límite conocido
Si cambia el `package_id` de un risk item ya emitido, el resumen no se entera; se corrige reconstruyendo el rango con `channel_billing_usage_rebuild(canal, desde, hasta)`.
:::

El arranque de un canal es el **Paso 0** en [Cómo crear un producto](./creacion-producto.md). Para un canal concreto documentado (Vidanta / landing), puedes seguir el enlace desde el sidebar a Integraciones.
