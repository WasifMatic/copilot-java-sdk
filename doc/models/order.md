
# Order

*This model accepts additional fields of type Object.*

## Structure

`Order`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `String` | Required | - | String getId() | setId(String id) |
| `UserId` | `String` | Required | - | String getUserId() | setUserId(String userId) |
| `Items` | [`List<OrderItem>`](../../doc/models/order-item.md) | Required | - | List<OrderItem> getItems() | setItems(List<OrderItem> items) |
| `Payment` | [`PaymentMethod`](../../doc/models/containers/payment-method.md) | Required | - | PaymentMethod getPayment() | setPayment(PaymentMethod payment) |
| `CreatedAt` | `LocalDateTime` | Required | - | LocalDateTime getCreatedAt() | setCreatedAt(LocalDateTime createdAt) |
| `Metadata` | `Map<String, String>` | Optional | - | Map<String, String> getMetadata() | setMetadata(Map<String, String> metadata) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "id": "id2",
  "userId": "userId2",
  "items": [
    {
      "sku": "sku6",
      "quantity": 22,
      "unitPrice": 246,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "payment": {
    "type": "Card",
    "last4": "last40",
    "cardBrand": "cardBrand6",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "createdAt": "2016-03-13T12:52:32.123Z",
  "metadata": {
    "key0": "metadata9"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

