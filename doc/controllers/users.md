# Users

```java
UsersApi usersApi = client.getUsersApi();
```

## Class Name

`UsersApi`

## Methods

* [List Users](../../doc/controllers/users.md#list-users)
* [Create User](../../doc/controllers/users.md#create-user)
* [Get User](../../doc/controllers/users.md#get-user)


# List Users

```java
CompletableFuture<ApiResponse<PagedUsers>> listUsersAsync(
    final Integer page,
    final Integer pageSize)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `page` | `Integer` | Query, Optional | **Default**: `1`<br><br>**Constraints**: `>= 1` |
| `pageSize` | `Integer` | Query, Optional | **Default**: `20`<br><br>**Constraints**: `>= 1`, `<= 100` |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PagedUsers`](../../doc/models/paged-users.md).

## Example Usage

```java
Integer page = 1;
Integer pageSize = 20;

usersApi.listUsersAsync(page, pageSize).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    Throwable cause = exception.getCause();

    if (cause instanceof AuthErrorException) {
        AuthErrorException authErrorException = (AuthErrorException) cause;
        authErrorException.printStackTrace();
    } else if (cause instanceof ServerErrorException) {
        ServerErrorException serverErrorException = (ServerErrorException) cause;
        serverErrorException.printStackTrace();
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
| 401 | Unauthorized (missing/invalid token) | [`AuthErrorException`](../../doc/models/auth-error-exception.md) |
| 500 | Internal Server Error | [`ServerErrorException`](../../doc/models/server-error-exception.md) |


# Create User

```java
CompletableFuture<ApiResponse<User>> createUserAsync(
    final UserCreateRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UserCreateRequest`](../../doc/models/user-create-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`User`](../../doc/models/user.md).

## Example Usage

```java
UserCreateRequest body = new UserCreateRequest.Builder(
    "email0"
)
.isActive(true)
.build();

usersApi.createUserAsync(body).thenAccept(result -> {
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
    } else if (cause instanceof ConflictErrorException) {
        ConflictErrorException conflictErrorException = (ConflictErrorException) cause;
        conflictErrorException.printStackTrace();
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
| 409 | Conflict (duplicate, version conflict) | [`ConflictErrorException`](../../doc/models/conflict-error-exception.md) |


# Get User

```java
CompletableFuture<ApiResponse<User>> getUserAsync(
    final String userId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userId` | `String` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`User`](../../doc/models/user.md).

## Example Usage

```java
String userId = "userId0";

usersApi.getUserAsync(userId).thenAccept(result -> {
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
    } else if (cause instanceof NotFoundErrorException) {
        NotFoundErrorException notFoundErrorException = (NotFoundErrorException) cause;
        notFoundErrorException.printStackTrace();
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
| 404 | Resource not found | [`NotFoundErrorException`](../../doc/models/not-found-error-exception.md) |

