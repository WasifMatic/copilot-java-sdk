
# Order Item

*This model accepts additional fields of type Object.*

## Structure

`OrderItem`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Sku` | `String` | Required | - | String getSku() | setSku(String sku) |
| `Quantity` | `int` | Required | **Constraints**: `>= 1` | int getQuantity() | setQuantity(int quantity) |
| `UnitPrice` | `int` | Required | **Constraints**: `>= 0` | int getUnitPrice() | setUnitPrice(int unitPrice) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "sku": "sku2",
  "quantity": 32,
  "unitPrice": 0,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

