---
displayed_sidebar: apiReferenceSidebar
---

# Shield: inventario de rutas

Listado **orientado a desarrollo**, agrupado por **dominio**. Las rutas reales incluyen parámetros dinámicos (`[riskItemId]`, `[claimId]`, etc.). Base: **`/api/shield`**.

**Nota:** El código fuente es la referencia definitiva: `apps/next/src/app/api/shield/**/route.ts` (más de cien rutas). Esta tabla resume la cobertura por namespace.

## Autenticación

| Ruta (patrón) | Namespaces |
|---------------|------------|
| `.../auth/authorize` | `v1`, `ia/v1`, `integrations/v1` |
| `.../auth/validator` | `ia/v1`, `integrations/v1` |

## Risk items

| Recurso (patrón) | Presente en |
|------------------|---------------|
| `.../risk-items` (lista / creación) | `v1`, `ia/v1`, `ia/v2`, `integrations/v1` |
| `.../risk-items/[riskItemId]` | `v1`, `ia/v1`, `ia/v2`, `integrations/v1` |
| `.../risk-items/[id]/variants` | `v1`, `ia/v1` |
| `.../risk-items/[id]/events` | `v1`, `ia/v1` |
| `.../risk-items/[id]/assets` | `v1`, `ia/v1` |
| `.../risk-items/[id]/cancel` | `v1`, `ia/v1` |
| `.../risk-items/[id]/rescissions` | `v1`, `ia/v1` |

## Reclamos (claims)

| Recurso (patrón) | Presente en |
|------------------|---------------|
| `.../claims` (lista) | `v1`, `ia/v1`, `ia/v2`, `integrations/v1`, `integrations/v2` |
| `.../claims/[claimId]` | `v1`, `ia/v1`, `ia/v2`, `integrations/v1`, `integrations/v2` |
| `.../claims/[id]/workflow` | `v1`, `ia/v1`, `ia/v2`, `integrations/v2`, `v2` |
| `.../claims/[id]/events` | `v1`, `integrations/v1` |
| `.../claims/[id]/assets` | `v1`, `ia/v1`, `ia/v2`, `integrations/v2`, `v2` |

## Pólizas y catálogo

| Recurso (patrón) | Presente en |
|------------------|---------------|
| `.../policies` | `v1`, `ia/v1`, `ia/v2` |
| `.../policies/[policyNumber]` | `v1`, `ia/v1` |
| `.../policies/[n]/versions`, `.../versions/[versionNumber]` | `v1`, `ia/v1` |
| `.../policies/[n]/subject-schema` | `v1`, `ia/v1` |
| `.../packages`, `.../packages/[packageId]` | `v1`, `ia/v1` |
| `.../products` | `v1`, `ia/v1` |
| `.../catalog` (lo que el canal puede vender, con precios) | `v1` |
| `.../coverages`, `.../coverages/[coverageId]` | `v1`, `ia/v1` |
| `.../variants`, `.../variants/[variantId]` | `v1`, `ia/v1` |
| `.../groups`, `.../groups/[groupId]` | `v1`, `ia/v1` |
| `.../subscriptions`, `.../subscriptions/[id]` | `v1`, `ia/v1` |

### Moneda en catálogo y ventas

Un canal puede vender en varias monedas; la moneda de cada venta es la del **producto** de la póliza. Los integradores no mandan moneda.

- **`POST /ia/v1/products`** acepta `currency` (código de 3 letras), que pasa a ser la moneda del producto y de sus pólizas; la respuesta incluye `currency_id`. Sin `currency`: si el canal vende una sola moneda se usa esa; si vende más de una, 422. Una moneda que el canal no vende: 422.
- **`POST /v1/risk-items`** calcula el precio y crea la orden en la moneda del producto de la póliza. `payment.unit_cost_currency` del cliente se ignora (y se registra si no coincide, como un precio distinto). Si alguna variante activa del paquete está en otra moneda, o el producto está en una moneda fuera de `SUPPORTED_CURRENCIES` (`USD`, `MXN`, `EUR`, `CLP`), responde 422 sin crear nada.
- **`GET /v1/catalog`** responde `{ "data": { "products": [...] } }`: cada producto trae su `currency` (ya **no** existe `data.currency` de primer nivel) y cada cobertura su `coverage_currency`, la moneda de `sum_insured` y `deductible`, que puede ser distinta de la del producto. Un paquete con alguna variante activa en otra moneda que la del producto no se muestra; un producto en una moneda que no se cobra sí aparece, aunque venderlo responda 422.

```json
{
  "data": {
    "products": [
      {
        "product_id": "...",
        "code": "VID-01",
        "policy_uid": "POL-VID",
        "policy_number": "P-0001",
        "currency": "EUR",
        "packages": [
          {
            "package_uid": "GOLD",
            "name": "Gold",
            "price": 30,
            "price_depends_on_subject": false,
            "coverages": [
              { "uid": "VAR_MED", "coverage_name": "Gastos medicos", "sum_insured": 50000, "deductible": null, "coverage_currency": "USD" }
            ]
          }
        ]
      }
    ]
  }
}
```

- **`GET /ia/v1/channels/[channelId]`** ya no devuelve `currency_id` (el canal no tiene una moneda única).

## Usuarios

| Recurso (patrón) | Presente en |
|------------------|---------------|
| `.../users` | `v1`, `ia/v1`, `ia/v2` |
| `.../users/[userId]` | `v1`, `ia/v1` |
| `.../users/by-email/[userEmail]` | `v1`, `ia/v1`, `integrations/v1` |
| `.../users/[id]/otp`, `.../verify-otp` | `v1`, `ia/v1` |
| `.../users/[id]/risk-items`, `.../claims` | `v1`, `ia/v1` |

## Integraciones y órdenes

| Recurso (patrón) | Namespaces |
|------------------|------------|
| `.../integrations/webhooks`, `.../webhooks/[webhookId]` | `v1`, `ia/v1` |
| `.../orders/[riskItemId]` | `integrations/v1` |
| `.../orders` (listado por **rango de fechas** de creación; `start_date`/`end_date` obligatorios, `status` opcional, paginación `from`/`to`, cap de 6 meses) | `v1` |
| `.../fenicio/orders`, `.../fenicio/orders/[id]`, `.../fenicio/stocks` (lectura Fenicio, **experimental / dev-only** — ver [Fenicio](../../integraciones/fenicio.md)) | `integrations/v1` |

## Otros

| Recurso | Namespaces |
|---------|------------|
| `.../channels/[channelId]` | `ia/v1` |
| `.../authorized-claimants/[authorized]` | `ia/v1` |

## Referencias

- [Introducción](./intro)
- [Superficies REST](../rest-superficies) (otros prefijos fuera de Shield)
