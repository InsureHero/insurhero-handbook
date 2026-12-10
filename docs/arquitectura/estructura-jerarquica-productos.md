# Estructura Lógica de Productos: Canal → Producto → Paquete → Variante → Cobertura

Este documento explica la estructura jerárquica de productos en InsureHero, detallando qué se configura en cada nivel (precios, reglas, moneda).

import EstructuraJerarquica from '@site/src/components/EstructuraJerarquica';

## Vista General de la Estructura

<EstructuraJerarquica />

## Diagramas de Estructura

Las vistas siguientes son **diagramas interactivos** (zoom y arrastre). **No** mostramos aquí el código fuente de los gráficos: solo el diagrama, para una lectura más clara.

### Diagrama de Relaciones (Entity Relationship)

import DiagramaER from '@site/src/components/DiagramaER';

<DiagramaER />

### Diagrama de Jerarquía Visual

import DiagramaJerarquiaVisual from '@site/src/components/DiagramaJerarquiaVisual';

<DiagramaJerarquiaVisual />

### Diagrama de Flujo de Configuración

import DiagramaFlujoConfiguracion from '@site/src/components/DiagramaFlujoConfiguracion';

<DiagramaFlujoConfiguracion />

### Diagrama de Cálculo de Precios

import DiagramaCalculoPrecios from '@site/src/components/DiagramaCalculoPrecios';

<DiagramaCalculoPrecios />

### Diagrama de Campos por Nivel

import DiagramaCamposPorNivel from '@site/src/components/DiagramaCamposPorNivel';

<DiagramaCamposPorNivel />

## Descripción Detallada por Nivel

### 1. CANAL (Channel)

El **Canal** es el nivel más alto de la jerarquía y representa una entidad que vende seguros a través de la plataforma InsureHero.

#### Configuración en este nivel:

- **Monedas (`channel_currencies`)**:
  - Un canal vende en **una o varias monedas** (1..N). No hay moneda base: todas valen lo mismo
  - Se guardan en la tabla `channel_currencies` (`channel_id`, `currency_id`, `status`, `deleted_at`; PK `(channel_id, currency_id)`), con RLS por `channel_id`
  - El set completo se reemplaza con el RPC atómico `set_channel_currencies`
  - El canal tiene siempre **al menos una moneda activa**: lo validan el formulario y el router, y un trigger rechaza la baja de la última
  - Dar de baja una moneda con variantes, paquetes o productos activos en ella se rechaza; la baja es lógica, así que lo histórico sigue apuntando a esa moneda
  - Las monedas del canal **sí pueden cambiarse** después de crearlo (ya no existe `channels.currency_id`)

- **País (country_id)**:
  - El país donde opera el canal
  - Se establece al crear el canal y **no puede modificarse** después
  - Referencia a la tabla `countries`

- **Configuración General**:
  - `name`: Nombre del canal
  - `api_key`: Clave API única para integraciones
  - `status`: Estado del canal (ACTIVE, INACTIVE)
  - `email`: Email del canal (también usado como remitente en ciertos envíos desde Edge Functions)
  - `phone_number`: Número de teléfono
  - **`timezone`**: Zona horaria en formato **IANA** (p. ej. `America/Mexico_City`). Se usa para interpretar **ventanas de tiempo “locales”** en reportes y skills (p. ej. correo agregado de errores de emisión junto con `pg_cron`). Detalle: [Notificaciones, skills y Supabase Edge](./notificaciones-skills-supabase.md).
  - `is_broker`: Indica si el canal es un broker
  - `allow_handshake`: Permite handshake
  - `allow_ia`: Habilita agente de IA
  - Configuración de chatbot (opcional)
  - Marca del canal (opcional, `brand_*`): ver [Módulo de Canales](../producto/modulo-canales.md)

#### Tabla en Base de Datos:
```sql
CREATE TABLE "channels" (
    id uuid PRIMARY KEY,
    country_id uuid NOT NULL,   -- País del canal (inmutable)
    name text NOT NULL,
    api_key uuid NOT NULL,
    status text DEFAULT 'ACTIVE',
    email text,
    timezone text,              -- IANA: hora local para reportes / skills (ver Edge + cron)
    -- ... otros campos
);

CREATE TABLE "channel_currencies" (
    channel_id uuid NOT NULL,
    currency_id uuid NOT NULL,  -- FK a currencies
    status text,
    deleted_at timestamptz,
    -- ... timestamps
    PRIMARY KEY (channel_id, currency_id)
);
```

---

### 2. PRODUCTO (Product)

El **Producto** agrupa uno o más paquetes y define características generales del producto de seguro.

#### Configuración en este nivel:

- **Código del Producto (code)**:
  - Identificador único del producto dentro del canal

- **Moneda (currency_id)**:
  - Moneda del producto y de **todas sus pólizas**: la moneda de una venta la define el producto de su póliza
  - Debe ser una moneda activa del canal, y todos los paquetes del producto deben estar en esa moneda
  - Moneda y paquetes se guardan juntos, en una transacción (RPC `set_product_packages`)
  - Si el producto ya tiene pólizas, su moneda no se puede cambiar (400)

- **Precios (pricing - JSONB)**:
  - Configuración de precios a nivel de producto
  - Puede contener reglas de precios generales
  - Estructura flexible en formato JSON

- **Características (features - JSONB)**:
  - Características y funcionalidades del producto
  - Configuración de características especiales

- **Ciclo de Vida (lifecycle - JSONB)**:
  - Configuración del ciclo de vida del producto
  - Define estados y transiciones del producto

- **Modificaciones (overrides - JSONB)**:
  - Permite sobrescribir configuraciones heredadas
  - Personalización específica del producto

#### Tabla en Base de Datos:
```sql
CREATE TABLE "products" (
    id uuid PRIMARY KEY,
    channel_id uuid NOT NULL,
    code text NOT NULL,
    currency_id uuid NOT NULL,   -- Moneda del producto (FK a currencies)
    pricing jsonb NOT NULL,      -- Configuración de precios
    features jsonb NOT NULL,      -- Características
    lifecycle jsonb NOT NULL,     -- Ciclo de vida
    overrides jsonb NOT NULL,     -- Modificaciones
    -- ... otros campos
);
```

#### Relación con Paquetes:
- Un producto puede tener múltiples paquetes (relación N:M a través de `products_packages`)
- Un paquete puede pertenecer a múltiples productos

---

### 3. PAQUETE (Package)

El **Paquete** agrupa variantes relacionadas y define reglas de precios a nivel de paquete.

#### Configuración en este nivel:

- **Nombre (name)**:
  - Nombre descriptivo del paquete

- **Descripción (description)**:
  - Descripción detallada del paquete

- **Moneda (currency_id)**:
  - Un paquete tiene una sola moneda, activa en el canal, y **todas sus variantes están en esa moneda**
  - Cambiar la moneda de un paquete se rechaza (400) si le quedan variantes de otra moneda (salvo que en la misma llamada lleguen variantes de la moneda nueva) o si está en productos de otra moneda
  - Moneda y variantes se cambian juntas, en una transacción (RPC `set_package_variants`)

- **Reglas de Precios (pricing_rules - JSONB)**:
  - **Tipo de precio (pricing_type)**:
    - `one_time`: Pago único
    - `recurring`: Pago recurrente
  - **Intervalo (interval)** (solo para recurring):
    - `day`: Diario
    - `week`: Semanal
    - `month`: Mensual
    - `year`: Anual
  - **Intervalo de conteo (interval_count)**:
    - Número de intervalos (ej: cada 2 meses)
  - **Ciclo de facturación (billing_cycle)**:
    - `start_of_month`: Inicio del mes
    - `end_of_month`: Fin del mes
    - `anniversary`: Aniversario
  - **Período de gracia (grace_period)** (opcional):
    - Días de gracia para pagos
  - **Período de prueba (trial_period)** (opcional):
    - Días de período de prueba

#### Tabla en Base de Datos:
```sql
CREATE TABLE "packages" (
    id uuid PRIMARY KEY,
    channel_id uuid NOT NULL,
    name text NOT NULL,
    description text,
    currency_id uuid NOT NULL,         -- Moneda del paquete (FK a currencies)
    pricing_rules jsonb DEFAULT '{}',  -- Reglas de precios
    -- ... otros campos
);
```

#### Ejemplo de pricing_rules:
```json
{
  "pricing_type": "recurring",
  "interval": "month",
  "interval_count": "1",
  "billing_cycle": "start_of_month",
  "grace_period": "7",
  "trial_period": "30"
}
```

#### Relación con Variantes:
- Un paquete puede tener múltiples variantes (relación N:M a través de `packages_variants`)
- Una variante puede pertenecer a múltiples paquetes

---

### 4. VARIANTE (Variant)

La **Variante** es el nivel donde se define el precio específico y las condiciones detalladas de la cobertura.

#### Configuración en este nivel:

- **Nombre (name)**:
  - Nombre de la variante

- **Moneda (currency_id)**:
  - Cada variante tiene **una sola moneda**, activa en el canal: la de `gross_price`, `net_price`, `taxes` y `markup`
  - Para vender lo mismo en otra moneda se crea **otra variante**, con sus propios montos. No hay conversión al vender
  - Cambiar la moneda de una variante se rechaza si está en un paquete de otra moneda

- **Moneda de cobertura (coverage_currency_id)**:
  - Moneda de `coverage_limits` y `deductible`. `null` significa la misma moneda de la variante
  - Puede ser cualquier moneda de `currencies`, aunque el canal no la venda (p. ej. prima en EUR y cobertura en USD)

- **Precio Bruto (gross_price)**:
  - Precio base de la variante
  - Puede ser una **expresión matemática** que se evalúa dinámicamente
  - Ejemplo: `"100 + (age * 2)"` donde `age` viene del `subject_schema`

- **Impuestos (taxes - JSONB)**:
  - Array de impuestos aplicables
  - Cada impuesto puede ser:
    - **Tipo rate**: Porcentaje sobre el precio bruto
    - **Tipo value**: Valor fijo
  - Ejemplo:
    ```json
    [
      {
        "name": "IVA",
        "rate": "0.16",
        "type": "rate"
      },
      {
        "name": "Tasa fija",
        "value": "50",
        "type": "value"
      }
    ]
    ```

- **Reglas de Precios (pricing_rules - JSONB)**:
  - Similar a las reglas del paquete, pero específicas de la variante
  - Pueden sobrescribir las reglas del paquete

- **Tipo de Precio (pricing_type)**:
  - `one_time` o `recurring`
  - Puede heredar del paquete o definirse específicamente

- **Markup (markup - JSONB)**:
  - Margen de ganancia adicional
  - Puede contener múltiples niveles de markup
  - Cada entrada tiene un `owner` (`channel` / `platform` / `insurer` / `broker`) que identifica al actor que cobra el margen. En el pricing de la orden los markups se agregan **por owner** (`markups_details`) y se mantienen separados de los impuestos legales (`taxes_details`).
  - Cada entrada puede ser un **monto fijo** o una **tasa** (`is_rate: true`, porcentaje sobre el `gross_price` de la variante).
  - Ejemplo:
    ```json
    [
      {
        "name": "Markup Canal",
        "owner": "channel",
        "gross_price": "50"
      }
    ]
    ```

- **Límites de Cobertura (coverage_limits)**:
  - Límite máximo de cobertura en valor numérico

- **Deducible (deductible)**:
  - Monto del deducible como texto (puede ser expresión)

- **Condiciones (conditions)**:
  - Texto descriptivo de las condiciones de la variante

- **Exclusiones (exclusions)**:
  - Texto descriptivo de las exclusiones

- **Esquema del Sujeto (subject_schema - JSONB)**:
  - Define los campos requeridos para el sujeto asegurado
  - Se usa para validar y calcular precios dinámicos
  - Ejemplo:
    ```json
    {
      "age": {
        "type": "number",
        "required": true,
        "label": "Edad"
      },
      "vehicle_value": {
        "type": "number",
        "required": true,
        "label": "Valor del vehículo"
      }
    }
    ```

- **Esquema de Reclamos (claim_schema - JSONB)**:
  - Define los campos requeridos para presentar un reclamo
  - Estructura similar a `subject_schema`

#### Tabla en Base de Datos:
```sql
CREATE TABLE "variants" (
    id uuid PRIMARY KEY,
    channel_id uuid NOT NULL,
    coverage_id uuid NOT NULL,      -- Relación con cobertura
    name text NOT NULL,
    currency_id uuid NOT NULL,       -- Moneda de precio, impuestos y markup
    coverage_currency_id uuid,       -- Moneda de cobertura y deducible (null = currency_id)
    gross_price text NOT NULL,       -- Expresión matemática
    taxes jsonb NOT NULL,            -- Array de impuestos
    pricing_rules jsonb,             -- Reglas de precios
    pricing_type text,               -- Tipo de precio
    markup jsonb NOT NULL,           -- Margen de ganancia
    coverage_limits numeric DEFAULT 0,
    deductible text,
    conditions text NOT NULL,
    exclusions text NOT NULL,
    subject_schema jsonb NOT NULL,   -- Esquema del sujeto
    claim_schema jsonb,              -- Esquema de reclamos
    -- ... otros campos
);
```

#### Cálculo de Precios:
El precio final se calcula:
1. Se evalúa `gross_price` usando los valores del `subject_schema`
2. Se aplican los impuestos (`taxes`)
3. Se aplica el markup (`markup`)
4. El precio neto = precio bruto - impuestos

---

### 5. COBERTURA (Coverage)

La **Cobertura** es el nivel más bajo y representa el tipo de seguro base proporcionado por una aseguradora.

#### Configuración en este nivel:

- **Nombre (name)**:
  - Nombre de la cobertura

- **Descripción (description)**:
  - Descripción detallada de la cobertura

- **Número de Cobertura del Asegurador (insurer_coverage_number)**:
  - Identificador de la cobertura en el sistema de la aseguradora

- **Tipo (type)**:
  - Tipo de cobertura (ej: "Vida", "Salud", "Auto", etc.)

- **Metadatos (metadata - JSONB)**:
  - Información adicional flexible en formato JSON

#### Tabla en Base de Datos:
```sql
CREATE TABLE "coverages" (
    id uuid PRIMARY KEY,
    channel_id uuid NOT NULL,
    insurer_id uuid,                -- Relación con aseguradora
    name text NOT NULL,
    description text,
    insurer_coverage_number text NOT NULL,
    type text,
    metadata jsonb DEFAULT '{}',
    -- ... otros campos
);
```

#### Relación con Variantes:
- Una cobertura puede tener múltiples variantes (1:N)
- Cada variante pertenece a una única cobertura

---

## Flujo de Configuración de Precios

### Herencia y Precedencia

1. **Moneda**: El **Canal** define qué monedas puede usar; **Producto**, **Paquete** y **Variante** tienen cada uno su moneda y deben coincidir entre sí (una variante solo entra en un paquete de su moneda, y un paquete solo en un producto de su moneda). La póliza y sus órdenes usan la moneda del producto
2. **Reglas de Precio**: 
   - Se pueden definir en **Paquete** y **Variante**
   - Las reglas de **Variante** tienen precedencia sobre las de **Paquete**
3. **Precio Base**: Se define en **Variante** (`gross_price`)
4. **Impuestos**: Se aplican en **Variante** sobre el precio bruto
5. **Markup**: Se aplica en **Variante** después de impuestos

### Ejemplo de Cálculo de Precio Final

```
Producto / Paquete / Variante: Moneda = USD

Variante:
  - gross_price = "1000 + (age * 50)"
  - taxes = [{"rate": "0.16", "type": "rate"}]
  - markup = [{"gross_price": "100"}]

Sujeto asegurado: age = 30

Cálculo:
  1. Precio base = 1000 + (30 * 50) = 2500 USD
  2. Impuesto (16%) = 2500 * 0.16 = 400 USD
  3. Precio con impuesto = 2500 + 400 = 2900 USD
  4. Markup = 100 USD
  5. Precio final bruto = 2900 + 100 = 3000 USD
  6. Precio neto = 3000 - 400 = 2600 USD
```

---

## Resumen de Configuraciones por Nivel

| Nivel | Moneda | Precios | Reglas | Esquemas | Otros |
|-------|--------|---------|--------|----------|-------|
| **Canal** | ✅ (1..N en `channel_currencies`) | ❌ | ❌ | ❌ | País, API Key, Marca, Configuración general |
| **Producto** | ✅ (currency_id) | ✅ (pricing JSONB) | ❌ | ❌ | Código, Features, Lifecycle, Overrides |
| **Paquete** | ✅ (currency_id) | ❌ | ✅ (pricing_rules JSONB) | ❌ | Nombre, Descripción |
| **Variante** | ✅ (currency_id, coverage_currency_id) | ✅ (gross_price, taxes, markup) | ✅ (pricing_rules JSONB) | ✅ (subject_schema, claim_schema) | Límites, Deducible, Condiciones, Exclusiones |
| **Cobertura** | ❌ | ❌ | ❌ | ❌ | Nombre, Tipo, Número de aseguradora |

---

## Notas Importantes

1. **Moneda**: El canal puede sumar o dar de baja monedas, pero cada transacción queda en la moneda del producto de su póliza (`orders.currency`, código ISO con FK a `currencies(code)`). La moneda de un producto con pólizas no puede cambiarse, ni la póliza puede pasar a un producto de otra moneda. Una venta sobre un paquete con alguna variante activa en otra moneda se rechaza (422 en Shield) sin crear la orden. Un producto en una moneda fuera de `SUPPORTED_CURRENCIES` (`USD`, `MXN`, `EUR`, `CLP`) se puede crear y aparece en el catálogo, pero venderlo con cobro responde 422.

2. **Expresiones Matemáticas**: El `gross_price` en Variantes puede usar expresiones que se evalúan dinámicamente usando valores del `subject_schema`.

3. **Relaciones N:M**: 
   - Productos ↔ Paquetes (a través de `products_packages`)
   - Paquetes ↔ Variantes (a través de `packages_variants`)

4. **Validaciones**:
   - Los UIDs deben ser únicos dentro del mismo canal
   - Los esquemas (`subject_schema`, `claim_schema`) tienen palabras reservadas que no pueden usarse

5. **Soft Delete**: Todas las tablas principales tienen `deleted_at` para implementar eliminación lógica.

---

## Del catálogo a la operación: risk items

La jerarquía anterior describe **qué puedes vender**. En la operación diaria, las ventas, integraciones y el portal del titular trabajan sobre **risk items**: la instancia concreta vinculada a un canal, un paquete, titular y variantes. Resumen conceptual y enlaces a APIs: **[Risk item (concepto central)](./risk-item.md)**.

---

## Referencias en el Código

- **Migración de Base de Datos**: `apps/next/supabase/migrations/20250204211512_remote_schema.sql`
- **Validaciones**: `apps/next/src/validations/`
- **Routers TRPC**: `apps/next/src/trpc/`
- **Utilidades de Paquetes**: `apps/next/src/utils/package.utils.ts`
- **Cálculo de Precios**: `apps/next/src/utils/processPayment.utils.ts`
