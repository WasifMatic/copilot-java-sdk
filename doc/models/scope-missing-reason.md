
# Scope Missing Reason

*This model accepts additional fields of type Object.*

## Structure

`ScopeMissingReason`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | `String` | Required, Constant | **Value**: `"ScopeMissing"` | String getType() | setType(String type) |
| `RequiredScope` | `String` | Required | - | String getRequiredScope() | setRequiredScope(String requiredScope) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "type": "ScopeMissing",
  "requiredScope": "requiredScope2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

