# AuthenticationApi

All URIs are relative to *https://api.hub.payzu.com.br/api/v1*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**postOauthToken**](AuthenticationApi.md#postOauthToken) | **POST** /oauth/token | Obter token de acesso |
| [**postOauthTokenWithHttpInfo**](AuthenticationApi.md#postOauthTokenWithHttpInfo) | **POST** /oauth/token | Obter token de acesso |



## postOauthToken

> OAuthToken postOauthToken(postOauthTokenRequest)

Obter token de acesso

Troca &#x60;client_id&#x60; e &#x60;client_secret&#x60; por um token de 15 minutos. A credencial vai no header &#x60;Authorization: Basic&#x60; ou no corpo, em &#x60;application/x-www-form-urlencoded&#x60; ou JSON. A rota limita as trocas por &#x60;client_id&#x60; e IP. A lista de IPs da credencial vale aqui também.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.AuthenticationApi;
import br.com.payzu.hub.api.AuthenticationApi.*;
import java.io.File;
import java.math.BigDecimal;
import java.net.URI;
import java.time.*;
import java.util.*;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.updateBaseUri("https://api.hub.payzu.com.br/api/v1");
        // Credential of the call. With more than one below, keep only the one you use.
        defaultClient.setRequestInterceptor(request -> request.header("Authorization", "Basic " + Base64.getEncoder().encodeToString("USER:PASSWORD".getBytes()))); // BasicAuth

        AuthenticationApi apiInstance = new AuthenticationApi(defaultClient);
        OAuthTokenRequest oauthTokenRequest = new OAuthTokenRequest(); // OAuthTokenRequest | 
        try {
            APIPostOauthTokenRequest request = APIPostOauthTokenRequest.newBuilder()
                .oauthTokenRequest(oauthTokenRequest)
                .build();
            OAuthToken result = apiInstance.postOauthToken(request);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling AuthenticationApi#postOauthToken");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            System.err.println("Response headers: " + e.getResponseHeaders());
            e.printStackTrace();
        }
    }
}
```

### Parameters

|    Name      |    Type       | Description   |     Notes    |
|------------- | ------------- | ------------- | -------------|
| postOauthTokenRequest | [**APIPostOauthTokenRequest**](AuthenticationApi.md#APIPostOauthTokenRequest)|-|-|

### Return type

[**OAuthToken**](OAuthToken.md)


### Authorization

[BasicAuth](../README.md#BasicAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Token emitido. |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **413** | Corpo da requisição acima de 1 MiB. |  -  |
| **429** | Cota de requisições excedida. |  * Retry-After - Segundos até poder repetir. <br>  |
| **500** | Erro interno do servidor. |  -  |
| **503** | Serviço de consulta ou limitador indisponível; nada foi feito. |  -  |

## postOauthTokenWithHttpInfo

> ApiResponse<OAuthToken> postOauthTokenWithHttpInfo(postOauthTokenRequest)

Obter token de acesso

Troca &#x60;client_id&#x60; e &#x60;client_secret&#x60; por um token de 15 minutos. A credencial vai no header &#x60;Authorization: Basic&#x60; ou no corpo, em &#x60;application/x-www-form-urlencoded&#x60; ou JSON. A rota limita as trocas por &#x60;client_id&#x60; e IP. A lista de IPs da credencial vale aqui também.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.ApiResponse;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.AuthenticationApi;
import br.com.payzu.hub.api.AuthenticationApi.*;
import java.io.File;
import java.math.BigDecimal;
import java.net.URI;
import java.time.*;
import java.util.*;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.updateBaseUri("https://api.hub.payzu.com.br/api/v1");
        // Credential of the call. With more than one below, keep only the one you use.
        defaultClient.setRequestInterceptor(request -> request.header("Authorization", "Basic " + Base64.getEncoder().encodeToString("USER:PASSWORD".getBytes()))); // BasicAuth

        AuthenticationApi apiInstance = new AuthenticationApi(defaultClient);
        OAuthTokenRequest oauthTokenRequest = new OAuthTokenRequest(); // OAuthTokenRequest | 
        try {
            APIPostOauthTokenRequest request = APIPostOauthTokenRequest.newBuilder()
                .oauthTokenRequest(oauthTokenRequest)
                .build();
            ApiResponse<OAuthToken> response = apiInstance.postOauthTokenWithHttpInfo(request);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling AuthenticationApi#postOauthToken");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Response headers: " + e.getResponseHeaders());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters

|    Name      |    Type       | Description   |     Notes    |
|------------- | ------------- | ------------- | -------------|
| postOauthTokenRequest | [**APIPostOauthTokenRequest**](AuthenticationApi.md#APIPostOauthTokenRequest)|-|-|

### Return type

ApiResponse<[**OAuthToken**](OAuthToken.md)>


### Authorization

[BasicAuth](../README.md#BasicAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Token emitido. |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **413** | Corpo da requisição acima de 1 MiB. |  -  |
| **429** | Cota de requisições excedida. |  * Retry-After - Segundos até poder repetir. <br>  |
| **500** | Erro interno do servidor. |  -  |
| **503** | Serviço de consulta ou limitador indisponível; nada foi feito. |  -  |


<a id="APIPostOauthTokenRequest"></a>
## APIPostOauthTokenRequest
### Properties

|     Name      |    Type       | Description   |     Notes    |
| ------------- | ------------- | ------------- | -------------|
| **oauthTokenRequest** | [**OAuthTokenRequest**](OAuthTokenRequest.md) |  | |


