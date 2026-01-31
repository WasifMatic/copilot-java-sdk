# Auth

```java
AuthApi authApi = client.getAuthApi();
```

## Class Name

`AuthApi`


# Login

:information_source: **Note** This endpoint does not require authentication.

```java
CompletableFuture<ApiResponse<LoginResponse>> loginAsync(
    final LoginRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`LoginRequest`](../../doc/models/login-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`LoginResponse`](../../doc/models/login-response.md).

## Example Usage

```java
LoginRequest body = new LoginRequest.Builder(
    "email0",
    "password0"
)
.build();

authApi.loginAsync(body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    Throwable cause = exception.getCause();

    if (cause instanceof ValidationErrorException) {
        ValidationErrorException validationErrorException = (ValidationErrorException) cause;
        validationErrorException.printStackTrace();
    } else if (cause instanceof AuthErrorException) {
        AuthErrorException authErrorException = (AuthErrorException) cause;
        authErrorException.printStackTrace();
    } else {
        // fallback for unexpected errors
        exception.printStackTrace();
    }

    return null;
});
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request (validation/format issues) | [`ValidationErrorException`](../../doc/models/validation-error-exception.md) |
| 401 | Unauthorized (missing/invalid token) | [`AuthErrorException`](../../doc/models/auth-error-exception.md) |

