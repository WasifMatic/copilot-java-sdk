
# Window

*This model accepts additional fields of type Object.*

## Structure

`Window`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `From` | `LocalDateTime` | Required | - | LocalDateTime getFrom() | setFrom(LocalDateTime from) |
| `To` | `LocalDateTime` | Required | - | LocalDateTime getTo() | setTo(LocalDateTime to) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "from": "2016-03-13T12:52:32.123Z",
  "to": "2016-03-13T12:52:32.123Z",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

