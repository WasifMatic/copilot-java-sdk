
# Auth Error Exception

allOf composes BaseError + auth object (object + string)

*This model accepts additional fields of type Object.*

## Structure

`AuthErrorException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Status` | `int` | Required | HTTP status code (int) | int getStatus() | setStatus(int status) |
| `Code` | `String` | Required | Stable machine-readable error code (string) | String getCode() | setCode(String code) |
| `Message` | `String` | Required | - | String getMessageField() | setMessageField(String messageField) |
| `TraceId` | `String` | Required | - | String getTraceId() | setTraceId(String traceId) |
| `Meta` | [`Map<String, AuthErrorMeta>`](../../doc/models/containers/auth-error-meta.md) | Optional | This is Map of a container for any-of cases. | Map<String, AuthErrorMeta> getMeta() | setMeta(Map<String, AuthErrorMeta> meta) |
| `CorrelationId` | `String` | Optional | - | String getCorrelationId() | setCorrelationId(String correlationId) |
| `Auth` | [`Auth`](../../doc/models/auth.md) | Required | - | Auth getAuth() | setAuth(Auth auth) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "status": 160,
  "code": "code2",
  "message": "message6",
  "traceId": "traceId6",
  "meta": {
    "key0": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "correlationId": "correlationId6",
  "auth": {
    "scheme": "scheme6",
    "reason": "String3",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

