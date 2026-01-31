
# Permission Error Exception

oneOf error reasons to test oneOf selection

*This model accepts additional fields of type Object.*

## Structure

`PermissionErrorException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Status` | `int` | Required | HTTP status code (int) | int getStatus() | setStatus(int status) |
| `Code` | `String` | Required | Stable machine-readable error code (string) | String getCode() | setCode(String code) |
| `Message` | `String` | Required | - | String getMessageField() | setMessageField(String messageField) |
| `TraceId` | `String` | Required | - | String getTraceId() | setTraceId(String traceId) |
| `Meta` | [`Map<String, PermissionErrorMeta>`](../../doc/models/containers/permission-error-meta.md) | Optional | This is Map of a container for any-of cases. | Map<String, PermissionErrorMeta> getMeta() | setMeta(Map<String, PermissionErrorMeta> meta) |
| `CorrelationId` | `String` | Optional | - | String getCorrelationId() | setCorrelationId(String correlationId) |
| `Reason` | [`PermissionErrorReason`](../../doc/models/containers/permission-error-reason.md) | Required | This is a container for one-of cases. | PermissionErrorReason getReason() | setReason(PermissionErrorReason reason) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "status": 126,
  "code": "code0",
  "message": "message2",
  "traceId": "traceId4",
  "reason": {
    "type": "RoleMissing",
    "requiredRole": "requiredRole4",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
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
  "correlationId": "correlationId2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

