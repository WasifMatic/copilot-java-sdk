
# Domain Error Exception

Domain rule violations (anyOf for detail shapes)

*This model accepts additional fields of type Object.*

## Structure

`DomainErrorException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Status` | `int` | Required | HTTP status code (int) | int getStatus() | setStatus(int status) |
| `Code` | `String` | Required | Stable machine-readable error code (string) | String getCode() | setCode(String code) |
| `Message` | `String` | Required | - | String getMessageField() | setMessageField(String messageField) |
| `TraceId` | `String` | Required | - | String getTraceId() | setTraceId(String traceId) |
| `Meta` | [`Map<String, DomainErrorMeta>`](../../doc/models/containers/domain-error-meta.md) | Optional | This is Map of a container for any-of cases. | Map<String, DomainErrorMeta> getMeta() | setMeta(Map<String, DomainErrorMeta> meta) |
| `CorrelationId` | `String` | Optional | - | String getCorrelationId() | setCorrelationId(String correlationId) |
| `Detail` | [`DomainErrorDetail`](../../doc/models/containers/domain-error-detail.md) | Optional | This is a container for any-of cases. | DomainErrorDetail getDetail() | setDetail(DomainErrorDetail detail) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "status": 98,
  "code": "code2",
  "message": "message4",
  "traceId": "traceId6",
  "meta": {
    "key0": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "correlationId": "correlationId4",
  "detail": "String1",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

