# Orders

```java
OrdersApi ordersApi = client.getOrdersApi();
```

## Class Name

`OrdersApi`


# Create Order

```java
CompletableFuture<ApiResponse<Order>> createOrderAsync(
    final OrderCreateRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`OrderCreateRequest`](../../doc/models/order-create-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`Order`](../../doc/models/order.md).

## Example Usage

```java
OrderCreateRequest body = new OrderCreateRequest.Builder(
    "userId6",
    Arrays.asList(
        new OrderItem.Builder(
            "sku6",
            22,
            246
        )
        .build()
    ),
    PaymentMethod.fromCardPayment(
        new CardPayment.Builder(
            "Card",
            "last40",
            "cardBrand6"
        )
        .build()
    )
)
.build();

ordersApi.createOrderAsync(body).thenAccept(result -> {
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
    } else if (cause instanceof DomainErrorException) {
        DomainErrorException domainErrorException = (DomainErrorException) cause;
        domainErrorException.printStackTrace();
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
| 400 | Bad Request (validation/format issues) | [`ValidationErrorException`](../../doc/models/validation-error-exception.md) |
| 401 | Unauthorized (missing/invalid token) | [`AuthErrorException`](../../doc/models/auth-error-exception.md) |
| 422 | Unprocessable Entity (domain rule failures) | [`DomainErrorException`](../../doc/models/domain-error-exception.md) |
| 500 | Internal Server Error | [`ServerErrorException`](../../doc/models/server-error-exception.md) |

