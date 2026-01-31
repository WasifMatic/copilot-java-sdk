
# Role Missing Reason

*This model accepts additional fields of type Object.*

## Structure

`RoleMissingReason`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | `String` | Required, Constant | **Value**: `"RoleMissing"` | String getType() | setType(String type) |
| `RequiredRole` | `String` | Required | - | String getRequiredRole() | setRequiredRole(String requiredRole) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "type": "RoleMissing",
  "requiredRole": "requiredRole4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

