
# Sample

*This model accepts additional fields of type Object.*

## Structure

`Sample`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `Value` | [`SampleValue`](../../doc/models/containers/sample-value.md) | Required | This is a container for any-of cases. | SampleValue getValue() | setValue(SampleValue value) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "name": "name6",
  "value": 157.32,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

