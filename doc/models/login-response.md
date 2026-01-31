
# Login Response

*This model accepts additional fields of type Object.*

## Structure

`LoginResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AccessToken` | `String` | Required | - | String getAccessToken() | setAccessToken(String accessToken) |
| `ExpiresInSeconds` | `int` | Required | - | int getExpiresInSeconds() | setExpiresInSeconds(int expiresInSeconds) |
| `RefreshToken` | `String` | Optional | Optional refresh token | String getRefreshToken() | setRefreshToken(String refreshToken) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "accessToken": "accessToken6",
  "expiresInSeconds": 188,
  "refreshToken": "refreshToken6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

