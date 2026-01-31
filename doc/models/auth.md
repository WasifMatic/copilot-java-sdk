
# Auth

*This model accepts additional fields of type Object.*

## Structure

`Auth`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Scheme` | `String` | Required | - | String getScheme() | setScheme(String scheme) |
| `Reason` | [`AuthReason2`](../../doc/models/containers/auth-reason-2.md) | Required | This is a container for one-of cases. | AuthReason2 getReason() | setReason(AuthReason2 reason) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "scheme": "scheme6",
  "reason": "String9",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

