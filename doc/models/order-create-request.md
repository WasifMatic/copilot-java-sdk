
# Order Create Request

*This model accepts additional fields of type Object.*

## Structure

`OrderCreateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `UserId` | `String` | Required | - | String getUserId() | setUserId(String userId) |
| `Items` | [`List<OrderItem>`](../../doc/models/order-item.md) | Required | **Constraints**: *Minimum Items*: `1` | List<OrderItem> getItems() | setItems(List<OrderItem> items) |
| `Payment` | [`PaymentMethod`](../../doc/models/containers/payment-method.md) | Required | - | PaymentMethod getPayment() | setPayment(PaymentMethod payment) |
| `Coupon` | [`OrderCreateRequestCoupon`](../../doc/models/containers/order-create-request-coupon.md) | Optional | This is a container for any-of cases. | OrderCreateRequestCoupon getCoupon() | setCoupon(OrderCreateRequestCoupon coupon) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "userId": "userId4",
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
  "coupon": "String1",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

