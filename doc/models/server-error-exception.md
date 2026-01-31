
# Server Error Exception

Server error with optional debug payload (JSON)

*This model accepts additional fields of type Object.*

## Structure

`ServerErrorException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Status` | `int` | Required | HTTP status code (int) | int getStatus() | setStatus(int status) |
| `Code` | `String` | Required | Stable machine-readable error code (string) | String getCode() | setCode(String code) |
| `Message` | `String` | Required | - | String getMessageField() | setMessageField(String messageField) |
| `TraceId` | `String` | Required | - | String getTraceId() | setTraceId(String traceId) |
| `Meta` | [`Map<String, ServerErrorMeta>`](../../doc/models/containers/server-error-meta.md) | Optional | This is Map of a container for any-of cases. | Map<String, ServerErrorMeta> getMeta() | setMeta(Map<String, ServerErrorMeta> meta) |
| `CorrelationId` | `String` | Optional | - | String getCorrelationId() | setCorrelationId(String correlationId) |
| `Debug` | [`JsonValue7`](../../doc/models/containers/json-value-7.md) | Optional | Free-form JSON value (object/array/string/number/boolean/null) | JsonValue7 getDebug() | setDebug(JsonValue7 debug) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "status": 46,
  "code": "code0",
  "message": "message2",
  "traceId": "traceId4",
  "meta": {
    "key0": {
      "key1": "val1",
      "key2": "val2"
    },
    "key1": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "correlationId": "correlationId2",
  "debug": {
    "key1": "val1",
    "key2": "val2"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

