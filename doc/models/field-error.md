
# Field Error

*This model accepts additional fields of type Object.*

## Structure

`FieldError`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `IsError` | `Boolean` | Optional | - | Boolean getIsError() | setIsError(Boolean isError) |
| `Field` | `String` | Required | - | String getField() | setField(String field) |
| `Issue` | `String` | Required | - | String getIssue() | setIssue(String issue) |
| `Meta` | [`Map<String, FieldErrorMeta>`](../../doc/models/containers/field-error-meta.md) | Optional | This is Map of a container for any-of cases. | Map<String, FieldErrorMeta> getMeta() | setMeta(Map<String, FieldErrorMeta> meta) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "isError": false,
  "field": "field6",
  "issue": "issue4",
  "meta": {
    "key0": "String2"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

