
# User

*This model accepts additional fields of type Object.*

## Structure

`User`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `String` | Required | - | String getId() | setId(String id) |
| `Email` | `String` | Required | - | String getEmail() | setEmail(String email) |
| `Age` | `Integer` | Optional | **Constraints**: `>= 0` | Integer getAge() | setAge(Integer age) |
| `IsActive` | `boolean` | Required | - | boolean getIsActive() | setIsActive(boolean isActive) |
| `Roles` | `List<String>` | Required | - | List<String> getRoles() | setRoles(List<String> roles) |
| `Preferences` | [`Map<String, UserPreferences>`](../../doc/models/containers/user-preferences.md) | Required | This is Map of a container for any-of cases. | Map<String, UserPreferences> getPreferences() | setPreferences(Map<String, UserPreferences> preferences) |
| `Profile` | [`JsonValue2`](../../doc/models/containers/json-value-2.md) | Optional | Free-form JSON value (object/array/string/number/boolean/null) | JsonValue2 getProfile() | setProfile(JsonValue2 profile) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "id": "id6",
  "email": "email0",
  "age": 220,
  "isActive": false,
  "roles": [
    "roles0",
    "roles9"
  ],
  "preferences": {
    "key0": "String5",
    "key1": "String6"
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

