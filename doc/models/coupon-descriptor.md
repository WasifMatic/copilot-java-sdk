
# Coupon Descriptor

*This model accepts additional fields of type Object.*

## Structure

`CouponDescriptor`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Code` | `String` | Required | - | String getCode() | setCode(String code) |
| `DiscountPercent` | `Integer` | Optional | **Constraints**: `>= 0`, `<= 100` | Integer getDiscountPercent() | setDiscountPercent(Integer discountPercent) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "code": "code0",
  "discountPercent": 8,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

