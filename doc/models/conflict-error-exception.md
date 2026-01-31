
# Conflict Error Exception

*This model accepts additional fields of type Object.*

## Structure

`ConflictErrorException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Status` | `int` | Required | HTTP status code (int) | int getStatus() | setStatus(int status) |
| `Code` | `String` | Required | Stable machine-readable error code (string) | String getCode() | setCode(String code) |
| `Message` | `String` | Required | - | String getMessageField() | setMessageField(String messageField) |
| `TraceId` | `String` | Required | - | String getTraceId() | setTraceId(String traceId) |
| `Meta` | [`Map<String, ConflictErrorMeta>`](../../doc/models/containers/conflict-error-meta.md) | Optional | This is Map of a container for any-of cases. | Map<String, ConflictErrorMeta> getMeta() | setMeta(Map<String, ConflictErrorMeta> meta) |
| `CorrelationId` | `String` | Optional | - | String getCorrelationId() | setCorrelationId(String correlationId) |
| `ConflictKey` | `String` | Optional | - | String getConflictKey() | setConflictKey(String conflictKey) |
| `ExistingId` | `String` | Optional | - | String getExistingId() | setExistingId(String existingId) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "status": 206,
  "code": "code8",
  "message": "message0",
  "traceId": "traceId2",
  "meta": {
    "key0": {
      "key1": "val1",
      "key2": "val2"
    },
    "key1": {
      "key1": "val1",
      "key2": "val2"
    },
    "key2": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "correlationId": "correlationId0",
  "conflictKey": "conflictKey8",
  "existingId": "existingId2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

