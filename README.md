
# Getting Started with Copilot Exception Handling Test API

## Introduction

Spec designed to test code-sample exception handling and response-schema selection.
Includes 400/401/etc. errors and schemas covering string/int/boolean/object/array/map/json/oneOf/anyOf/allOf/null.

## Install the Package

Install the SDK by adding the following dependency in your project's pom.xml file:

```xml
<dependency>
  <groupId>ai.apimatic</groupId>
  <artifactId>cursorapimatic</artifactId>
  <version>1.0.0</version>
</dependency>
```

You can also view the package at:
https://central.sonatype.com/artifact/ai.apimatic/cursorapimatic/1.0.0

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/WasifMatic/copilot-java-sdk/tree/1.0.0/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| httpClientConfig | [`Consumer<HttpClientConfiguration.Builder>`](https://www.github.com/WasifMatic/copilot-java-sdk/tree/1.0.0/doc/http-client-configuration-builder.md) | Set up Http Client Configuration instance. |
| loggingConfig | [`Consumer<ApiLoggingConfiguration.Builder>`](https://www.github.com/WasifMatic/copilot-java-sdk/tree/1.0.0/doc/api-logging-configuration-builder.md) | Set up Logging Configuration instance. |
| bearerAuthCredentials | [`BearerAuthCredentials`](https://www.github.com/WasifMatic/copilot-java-sdk/tree/1.0.0/doc/auth/oauth-2-bearer-token.md) | The Credentials Setter for OAuth 2 Bearer token |

The API client can be initialized as follows:

```java
import localhost4010.CopilotExceptionHandlingTestApiClient;
import localhost4010.authentication.BearerAuthModel;
import localhost4010.exceptions.ApiException;
import localhost4010.http.response.ApiResponse;
import org.slf4j.event.Level;

public class Program {
    public static void main(String[] args) {
        CopilotExceptionHandlingTestApiClient client = new CopilotExceptionHandlingTestApiClient.Builder()
            .loggingConfig(builder -> builder
                    .level(Level.DEBUG)
                    .requestConfig(logConfigBuilder -> logConfigBuilder.body(true))
                    .responseConfig(logConfigBuilder -> logConfigBuilder.headers(true)))
            .httpClientConfig(configBuilder -> configBuilder
                    .timeout(0))
            .bearerAuthCredentials(new BearerAuthModel.Builder(
                    "AccessToken"
                )
                .build())
            .build();

    }
}
```

## Authorization

This API uses the following authentication schemes.

* [`bearerAuth (OAuth 2 Bearer token)`](https://www.github.com/WasifMatic/copilot-java-sdk/tree/1.0.0/doc/auth/oauth-2-bearer-token.md)

## List of APIs

* [Users](https://www.github.com/WasifMatic/copilot-java-sdk/tree/1.0.0/doc/controllers/users.md)
* [Orders](https://www.github.com/WasifMatic/copilot-java-sdk/tree/1.0.0/doc/controllers/orders.md)
* [Auth](https://www.github.com/WasifMatic/copilot-java-sdk/tree/1.0.0/doc/controllers/auth.md)
* [Reports](https://www.github.com/WasifMatic/copilot-java-sdk/tree/1.0.0/doc/controllers/reports.md)

## SDK Infrastructure

### Configuration

* [ApiLoggingConfiguration](https://www.github.com/WasifMatic/copilot-java-sdk/tree/1.0.0/doc/api-logging-configuration.md)
* [ApiLoggingConfiguration.Builder](https://www.github.com/WasifMatic/copilot-java-sdk/tree/1.0.0/doc/api-logging-configuration-builder.md)
* [ApiRequestLoggingConfiguration.Builder](https://www.github.com/WasifMatic/copilot-java-sdk/tree/1.0.0/doc/api-request-logging-configuration-builder.md)
* [ApiResponseLoggingConfiguration.Builder](https://www.github.com/WasifMatic/copilot-java-sdk/tree/1.0.0/doc/api-response-logging-configuration-builder.md)
* [Configuration Interface](https://www.github.com/WasifMatic/copilot-java-sdk/tree/1.0.0/doc/configuration-interface.md)
* [HttpClientConfiguration](https://www.github.com/WasifMatic/copilot-java-sdk/tree/1.0.0/doc/http-client-configuration.md)
* [HttpClientConfiguration.Builder](https://www.github.com/WasifMatic/copilot-java-sdk/tree/1.0.0/doc/http-client-configuration-builder.md)
* [HttpProxyConfiguration](https://www.github.com/WasifMatic/copilot-java-sdk/tree/1.0.0/doc/http-proxy-configuration.md)
* [HttpProxyConfiguration.Builder](https://www.github.com/WasifMatic/copilot-java-sdk/tree/1.0.0/doc/http-proxy-configuration-builder.md)

### HTTP

* [Headers](https://www.github.com/WasifMatic/copilot-java-sdk/tree/1.0.0/doc/headers.md)
* [HttpCallback Interface](https://www.github.com/WasifMatic/copilot-java-sdk/tree/1.0.0/doc/http-callback-interface.md)
* [HttpContext](https://www.github.com/WasifMatic/copilot-java-sdk/tree/1.0.0/doc/http-context.md)
* [HttpBodyRequest](https://www.github.com/WasifMatic/copilot-java-sdk/tree/1.0.0/doc/http-body-request.md)
* [HttpRequest](https://www.github.com/WasifMatic/copilot-java-sdk/tree/1.0.0/doc/http-request.md)
* [HttpResponse](https://www.github.com/WasifMatic/copilot-java-sdk/tree/1.0.0/doc/http-response.md)
* [HttpStringResponse](https://www.github.com/WasifMatic/copilot-java-sdk/tree/1.0.0/doc/http-string-response.md)

### Utilities

* [ApiException](https://www.github.com/WasifMatic/copilot-java-sdk/tree/1.0.0/doc/api-exception.md)
* [ApiResponse](https://www.github.com/WasifMatic/copilot-java-sdk/tree/1.0.0/doc/api-response.md)
* [ApiHelper](https://www.github.com/WasifMatic/copilot-java-sdk/tree/1.0.0/doc/api-helper.md)
* [FileWrapper](https://www.github.com/WasifMatic/copilot-java-sdk/tree/1.0.0/doc/file-wrapper.md)
* [DateTimeHelper](https://www.github.com/WasifMatic/copilot-java-sdk/tree/1.0.0/doc/date-time-helper.md)

