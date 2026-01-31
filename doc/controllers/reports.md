# Reports

```java
ReportsApi reportsApi = client.getReportsApi();
```

## Class Name

`ReportsApi`


# Get Metrics

```java
CompletableFuture<ApiResponse<MetricsResponse>> getMetricsAsync(
    final LocalDateTime from,
    final LocalDateTime to)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `from` | `LocalDateTime` | Query, Required | - |
| `to` | `LocalDateTime` | Query, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`MetricsResponse`](../../doc/models/metrics-response.md).

## Example Usage

```java
LocalDateTime from = DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z");
LocalDateTime to = DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z");

reportsApi.getMetricsAsync(from, to).thenAccept(result -> {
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
    } else if (cause instanceof PermissionErrorException) {
        PermissionErrorException permissionErrorException = (PermissionErrorException) cause;
        permissionErrorException.printStackTrace();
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
| 403 | Forbidden (authenticated but not allowed) | [`PermissionErrorException`](../../doc/models/permission-error-exception.md) |

