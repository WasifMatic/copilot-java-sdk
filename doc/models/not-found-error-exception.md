
# Not Found Error Exception

*This model accepts additional fields of type Object.*

## Structure

`NotFoundErrorException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Status` | `int` | Required | HTTP status code (int) | int getStatus() | setStatus(int status) |
| `Code` | `String` | Required | Stable machine-readable error code (string) | String getCode() | setCode(String code) |
| `Message` | `String` | Required | - | String getMessageField() | setMessageField(String messageField) |
| `TraceId` | `String` | Required | - | String getTraceId() | setTraceId(String traceId) |
| `Meta` | [`Map<String, NotFoundErrorMeta>`](../../doc/models/containers/not-found-error-meta.md) | Optional | This is Map of a container for any-of cases. | Map<String, NotFoundErrorMeta> getMeta() | setMeta(Map<String, NotFoundErrorMeta> meta) |
| `CorrelationId` | `String` | Optional | - | String getCorrelationId() | setCorrelationId(String correlationId) |
| `ResourceType` | `String` | Optional | - | String getResourceType() | setResourceType(String resourceType) |
| `ResourceId` | `String` | Optional | - | String getResourceId() | setResourceId(String resourceId) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "status": 84,
  "code": "code6",
  "message": "message8",
  "traceId": "traceId0",
  "meta": {
    "key0": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "correlationId": "correlationId8",
  "resourceType": "resourceType2",
  "resourceId": "resourceId8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

