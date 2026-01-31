
# User Create Request

*This model accepts additional fields of type Object.*

## Structure

`UserCreateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Email` | `String` | Required | - | String getEmail() | setEmail(String email) |
| `Age` | `Integer` | Optional | - | Integer getAge() | setAge(Integer age) |
| `IsActive` | `Boolean` | Optional | **Default**: `true` | Boolean getIsActive() | setIsActive(Boolean isActive) |
| `Roles` | `List<String>` | Optional | - | List<String> getRoles() | setRoles(List<String> roles) |
| `Preferences` | [`Map<String, UserCreateRequestPreferences>`](../../doc/models/containers/user-create-request-preferences.md) | Optional | This is Map of a container for any-of cases. | Map<String, UserCreateRequestPreferences> getPreferences() | setPreferences(Map<String, UserCreateRequestPreferences> preferences) |
| `Profile` | [`JsonValue4`](../../doc/models/containers/json-value-4.md) | Optional | Free-form JSON value (object/array/string/number/boolean/null) | JsonValue4 getProfile() | setProfile(JsonValue4 profile) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "email": "email4",
  "isActive": true,
  "age": 240,
  "roles": [
    "roles6"
  ],
  "preferences": {
    "key0": "String1",
    "key1": "String2",
    "key2": "String3"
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
```

