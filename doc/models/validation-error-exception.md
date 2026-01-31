
# Validation Error Exception

allOf composes BaseError + fieldErrors array

*This model accepts additional fields of type Object.*

## Structure

`ValidationErrorException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Status` | `int` | Required | HTTP status code (int) | int getStatus() | setStatus(int status) |
| `Code` | `String` | Required | Stable machine-readable error code (string) | String getCode() | setCode(String code) |
| `Message` | `String` | Required | - | String getMessageField() | setMessageField(String messageField) |
| `TraceId` | `String` | Required | - | String getTraceId() | setTraceId(String traceId) |
| `Meta` | [`Map<String, ValidationErrorMeta>`](../../doc/models/containers/validation-error-meta.md) | Optional | This is Map of a container for any-of cases. | Map<String, ValidationErrorMeta> getMeta() | setMeta(Map<String, ValidationErrorMeta> meta) |
| `CorrelationId` | `String` | Optional | - | String getCorrelationId() | setCorrelationId(String correlationId) |
| `FieldErrors` | [`List<FieldError>`](../../doc/models/field-error.md) | Required | - | List<FieldError> getFieldErrors() | setFieldErrors(List<FieldError> fieldErrors) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "status": 50,
  "code": "code6",
  "message": "message8",
  "traceId": "traceId0",
  "fieldErrors": [
    {
      "isError": false,
      "field": "field2",
      "issue": "issue6",
      "meta": {
        "key0": "String8"
      },
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "meta": {
    "key0": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "correlationId": "correlationId8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

