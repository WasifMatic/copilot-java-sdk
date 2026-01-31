
# Metrics Response

*This model accepts additional fields of type Object.*

## Structure

`MetricsResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Window` | [`Window`](../../doc/models/window.md) | Required | - | Window getWindow() | setWindow(Window window) |
| `Counters` | `Map<String, Integer>` | Required | - | Map<String, Integer> getCounters() | setCounters(Map<String, Integer> counters) |
| `Samples` | [`List<Sample>`](../../doc/models/sample.md) | Required | - | List<Sample> getSamples() | setSamples(List<Sample> samples) |
| `Extras` | [`JsonValue5`](../../doc/models/containers/json-value-5.md) | Required | Free-form JSON value (object/array/string/number/boolean/null) | JsonValue5 getExtras() | setExtras(JsonValue5 extras) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "window": {
    "from": "2016-03-13T12:52:32.123Z",
    "to": "2016-03-13T12:52:32.123Z",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "counters": {
    "key0": 75,
    "key1": 76
  },
  "samples": [
    {
      "name": "name4",
      "value": 15.7,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "extras": {
    "key1": "val1",
    "key2": "val2"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

