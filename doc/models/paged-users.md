
# Paged Users

*This model accepts additional fields of type Object.*

## Structure

`PagedUsers`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Items` | [`List<User>`](../../doc/models/user.md) | Required | - | List<User> getItems() | setItems(List<User> items) |
| `Page` | `int` | Required | - | int getPage() | setPage(int page) |
| `PageSize` | `int` | Required | - | int getPageSize() | setPageSize(int pageSize) |
| `Total` | `int` | Required | - | int getTotal() | setTotal(int total) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "items": [
    {
      "id": "id8",
      "email": "email8",
      "age": 204,
      "isActive": false,
      "roles": [
        "roles8"
      ],
      "preferences": {
        "key0": "String5",
        "key1": "String4"
      },
      "profile": {
        "key1": "val1",
        "key2": "val2"
      },
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "page": 158,
  "pageSize": 246,
  "total": 138,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

