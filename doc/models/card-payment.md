
# Card Payment

*This model accepts additional fields of type Object.*

## Structure

`CardPayment`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | `String` | Required | - | String getType() | setType(String type) |
| `Last4` | `String` | Required | **Constraints**: *Pattern*: `^[0-9]{4}$` | String getLast4() | setLast4(String last4) |
| `CardBrand` | `String` | Required | - | String getCardBrand() | setCardBrand(String cardBrand) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "type": "type6",
  "last4": "last40",
  "cardBrand": "cardBrand6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

