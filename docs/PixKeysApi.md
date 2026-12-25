# PixKeysApi

All URIs are relative to *https://api.hub.payzu.com.br/api/v1*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**deletePixKey**](PixKeysApi.md#deletePixKey) | **DELETE** /transactions/pix-keys/{pixKeyId} | Apagar chave Pix |
| [**deletePixKeyWithHttpInfo**](PixKeysApi.md#deletePixKeyWithHttpInfo) | **DELETE** /transactions/pix-keys/{pixKeyId} | Apagar chave Pix |
| [**getPixKeys**](PixKeysApi.md#getPixKeys) | **GET** /transactions/pix-keys | Listar chaves Pix |
| [**getPixKeysWithHttpInfo**](PixKeysApi.md#getPixKeysWithHttpInfo) | **GET** /transactions/pix-keys | Listar chaves Pix |
| [**postPixKey**](PixKeysApi.md#postPixKey) | **POST** /transactions/pix-keys | Criar chave Pix |
| [**postPixKeyWithHttpInfo**](PixKeysApi.md#postPixKeyWithHttpInfo) | **POST** /transactions/pix-keys | Criar chave Pix |
| [**putPixKeyDefault**](PixKeysApi.md#putPixKeyDefault) | **PUT** /transactions/pix-keys/{pixKeyId}/default | Definir chave padrão |
| [**putPixKeyDefaultWithHttpInfo**](PixKeysApi.md#putPixKeyDefaultWithHttpInfo) | **PUT** /transactions/pix-keys/{pixKeyId}/default | Definir chave padrão |



## deletePixKey

> void deletePixKey(deletePixKeyRequest)

Apagar chave Pix

Escopo: &#x60;PIX_KEY_WRITE&#x60;.  Remove a chave da conta e do DICT. A chave padrão não pode ser apagada. Apagar de novo uma chave já apagada responde &#x60;404&#x60;.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.PixKeysApi;
import br.com.payzu.hub.api.PixKeysApi.*;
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
        defaultClient.setRequestInterceptor(request -> request.header("Authorization", "Bearer YOUR KEY")); // BearerAuth

        PixKeysApi apiInstance = new PixKeysApi(defaultClient);
        String pixKeyId = "cmu5k2x0a000301s6ab12cd34"; // String | Identificador da chave (`id`), não o valor dela.
        try {
            APIDeletePixKeyRequest request = APIDeletePixKeyRequest.newBuilder()
                .pixKeyId(pixKeyId)
                .build();
            apiInstance.deletePixKey(request);
        } catch (ApiException e) {
            System.err.println("Exception when calling PixKeysApi#deletePixKey");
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
| deletePixKeyRequest | [**APIDeletePixKeyRequest**](PixKeysApi.md#APIDeletePixKeyRequest)|-|-|

### Return type


null (empty response body)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | Sem corpo. |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **404** | Não encontrado, ou de outra conta. |  -  |
| **412** | Falta um passo antes desta operação. |  -  |
| **422** | Recusa de regra de negócio. |  -  |
| **500** | Erro interno do servidor. |  -  |
| **502** | O banco parceiro não respondeu ou recusou. |  -  |

## deletePixKeyWithHttpInfo

> ApiResponse<Void> deletePixKeyWithHttpInfo(deletePixKeyRequest)

Apagar chave Pix

Escopo: &#x60;PIX_KEY_WRITE&#x60;.  Remove a chave da conta e do DICT. A chave padrão não pode ser apagada. Apagar de novo uma chave já apagada responde &#x60;404&#x60;.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.ApiResponse;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.PixKeysApi;
import br.com.payzu.hub.api.PixKeysApi.*;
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
        defaultClient.setRequestInterceptor(request -> request.header("Authorization", "Bearer YOUR KEY")); // BearerAuth

        PixKeysApi apiInstance = new PixKeysApi(defaultClient);
        String pixKeyId = "cmu5k2x0a000301s6ab12cd34"; // String | Identificador da chave (`id`), não o valor dela.
        try {
            APIDeletePixKeyRequest request = APIDeletePixKeyRequest.newBuilder()
                .pixKeyId(pixKeyId)
                .build();
            ApiResponse<Void> response = apiInstance.deletePixKeyWithHttpInfo(request);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
        } catch (ApiException e) {
            System.err.println("Exception when calling PixKeysApi#deletePixKey");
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
| deletePixKeyRequest | [**APIDeletePixKeyRequest**](PixKeysApi.md#APIDeletePixKeyRequest)|-|-|

### Return type


ApiResponse<Void>

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | Sem corpo. |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **404** | Não encontrado, ou de outra conta. |  -  |
| **412** | Falta um passo antes desta operação. |  -  |
| **422** | Recusa de regra de negócio. |  -  |
| **500** | Erro interno do servidor. |  -  |
| **502** | O banco parceiro não respondeu ou recusou. |  -  |


<a id="APIDeletePixKeyRequest"></a>
## APIDeletePixKeyRequest
### Properties

|     Name      |    Type       | Description   |     Notes    |
| ------------- | ------------- | ------------- | -------------|
| **pixKeyId** | **String** | Identificador da chave (&#x60;id&#x60;), não o valor dela. | |



## getPixKeys

> List<PixKey> getPixKeys()

Listar chaves Pix

Escopo: &#x60;PIX_KEY_READ&#x60;.  Chaves da conta: a padrão primeiro e, entre as outras, da mais antiga para a mais nova.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.PixKeysApi;
import br.com.payzu.hub.api.PixKeysApi.*;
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
        defaultClient.setRequestInterceptor(request -> request.header("Authorization", "Bearer YOUR KEY")); // BearerAuth

        PixKeysApi apiInstance = new PixKeysApi(defaultClient);
        try {
            List<PixKey> result = apiInstance.getPixKeys();
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling PixKeysApi#getPixKeys");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            System.err.println("Response headers: " + e.getResponseHeaders());
            e.printStackTrace();
        }
    }
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**List&lt;PixKey&gt;**](PixKey.md)


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Chaves da conta. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **500** | Erro interno do servidor. |  -  |

## getPixKeysWithHttpInfo

> ApiResponse<List<PixKey>> getPixKeysWithHttpInfo()

Listar chaves Pix

Escopo: &#x60;PIX_KEY_READ&#x60;.  Chaves da conta: a padrão primeiro e, entre as outras, da mais antiga para a mais nova.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.ApiResponse;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.PixKeysApi;
import br.com.payzu.hub.api.PixKeysApi.*;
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
        defaultClient.setRequestInterceptor(request -> request.header("Authorization", "Bearer YOUR KEY")); // BearerAuth

        PixKeysApi apiInstance = new PixKeysApi(defaultClient);
        try {
            ApiResponse<List<PixKey>> response = apiInstance.getPixKeysWithHttpInfo();
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling PixKeysApi#getPixKeys");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Response headers: " + e.getResponseHeaders());
            System.err.println("Reason: " + e.getResponseBody());
            e.printStackTrace();
        }
    }
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

ApiResponse<[**List&lt;PixKey&gt;**](PixKey.md)>


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Chaves da conta. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **500** | Erro interno do servidor. |  -  |


## postPixKey

> PixKey postPixKey(postPixKeyRequest)

Criar chave Pix

Escopo: &#x60;PIX_KEY_WRITE&#x60;.  Registra uma chave na conta, já ativa no banco parceiro. A primeira chave da conta nasce padrão. O banco parceiro cria &#x60;EVP&#x60; e &#x60;CNPJ&#x60;; a de &#x60;CPF&#x60; depende do banco parceiro da conta.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.PixKeysApi;
import br.com.payzu.hub.api.PixKeysApi.*;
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
        defaultClient.setRequestInterceptor(request -> request.header("Authorization", "Bearer YOUR KEY")); // BearerAuth

        PixKeysApi apiInstance = new PixKeysApi(defaultClient);
        CreatePixKey createPixKey = new CreatePixKey(); // CreatePixKey | 
        try {
            APIPostPixKeyRequest request = APIPostPixKeyRequest.newBuilder()
                .createPixKey(createPixKey)
                .build();
            PixKey result = apiInstance.postPixKey(request);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling PixKeysApi#postPixKey");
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
| postPixKeyRequest | [**APIPostPixKeyRequest**](PixKeysApi.md#APIPostPixKeyRequest)|-|-|

### Return type

[**PixKey**](PixKey.md)


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Chave criada. |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **409** | Conflito com o estado atual. |  -  |
| **412** | Falta um passo antes desta operação. |  -  |
| **413** | Corpo da requisição acima de 1 MiB. |  -  |
| **422** | Recusa de regra de negócio. |  -  |
| **500** | Erro interno do servidor. |  -  |
| **502** | O banco parceiro não respondeu ou recusou. |  -  |

## postPixKeyWithHttpInfo

> ApiResponse<PixKey> postPixKeyWithHttpInfo(postPixKeyRequest)

Criar chave Pix

Escopo: &#x60;PIX_KEY_WRITE&#x60;.  Registra uma chave na conta, já ativa no banco parceiro. A primeira chave da conta nasce padrão. O banco parceiro cria &#x60;EVP&#x60; e &#x60;CNPJ&#x60;; a de &#x60;CPF&#x60; depende do banco parceiro da conta.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.ApiResponse;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.PixKeysApi;
import br.com.payzu.hub.api.PixKeysApi.*;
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
        defaultClient.setRequestInterceptor(request -> request.header("Authorization", "Bearer YOUR KEY")); // BearerAuth

        PixKeysApi apiInstance = new PixKeysApi(defaultClient);
        CreatePixKey createPixKey = new CreatePixKey(); // CreatePixKey | 
        try {
            APIPostPixKeyRequest request = APIPostPixKeyRequest.newBuilder()
                .createPixKey(createPixKey)
                .build();
            ApiResponse<PixKey> response = apiInstance.postPixKeyWithHttpInfo(request);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling PixKeysApi#postPixKey");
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
| postPixKeyRequest | [**APIPostPixKeyRequest**](PixKeysApi.md#APIPostPixKeyRequest)|-|-|

### Return type

ApiResponse<[**PixKey**](PixKey.md)>


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Chave criada. |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **409** | Conflito com o estado atual. |  -  |
| **412** | Falta um passo antes desta operação. |  -  |
| **413** | Corpo da requisição acima de 1 MiB. |  -  |
| **422** | Recusa de regra de negócio. |  -  |
| **500** | Erro interno do servidor. |  -  |
| **502** | O banco parceiro não respondeu ou recusou. |  -  |


<a id="APIPostPixKeyRequest"></a>
## APIPostPixKeyRequest
### Properties

|     Name      |    Type       | Description   |     Notes    |
| ------------- | ------------- | ------------- | -------------|
| **createPixKey** | [**CreatePixKey**](CreatePixKey.md) |  | |



## putPixKeyDefault

> void putPixKeyDefault(putPixKeyDefaultRequest)

Definir chave padrão

Escopo: &#x60;PIX_KEY_WRITE&#x60;.  Define a chave padrão da conta, que recebe cobrança e transferência. A troca vale também no banco parceiro. Responde &#x60;204&#x60;, sem corpo.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.PixKeysApi;
import br.com.payzu.hub.api.PixKeysApi.*;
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
        defaultClient.setRequestInterceptor(request -> request.header("Authorization", "Bearer YOUR KEY")); // BearerAuth

        PixKeysApi apiInstance = new PixKeysApi(defaultClient);
        String pixKeyId = "cmu5k2x0a000301s6ab12cd34"; // String | Identificador da chave (`id`), não o valor dela.
        try {
            APIPutPixKeyDefaultRequest request = APIPutPixKeyDefaultRequest.newBuilder()
                .pixKeyId(pixKeyId)
                .build();
            apiInstance.putPixKeyDefault(request);
        } catch (ApiException e) {
            System.err.println("Exception when calling PixKeysApi#putPixKeyDefault");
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
| putPixKeyDefaultRequest | [**APIPutPixKeyDefaultRequest**](PixKeysApi.md#APIPutPixKeyDefaultRequest)|-|-|

### Return type


null (empty response body)

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | Sem corpo. |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **404** | Não encontrado, ou de outra conta. |  -  |
| **412** | Falta um passo antes desta operação. |  -  |
| **422** | Recusa de regra de negócio. |  -  |
| **500** | Erro interno do servidor. |  -  |
| **502** | O banco parceiro não respondeu ou recusou. |  -  |

## putPixKeyDefaultWithHttpInfo

> ApiResponse<Void> putPixKeyDefaultWithHttpInfo(putPixKeyDefaultRequest)

Definir chave padrão

Escopo: &#x60;PIX_KEY_WRITE&#x60;.  Define a chave padrão da conta, que recebe cobrança e transferência. A troca vale também no banco parceiro. Responde &#x60;204&#x60;, sem corpo.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.ApiResponse;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.PixKeysApi;
import br.com.payzu.hub.api.PixKeysApi.*;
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
        defaultClient.setRequestInterceptor(request -> request.header("Authorization", "Bearer YOUR KEY")); // BearerAuth

        PixKeysApi apiInstance = new PixKeysApi(defaultClient);
        String pixKeyId = "cmu5k2x0a000301s6ab12cd34"; // String | Identificador da chave (`id`), não o valor dela.
        try {
            APIPutPixKeyDefaultRequest request = APIPutPixKeyDefaultRequest.newBuilder()
                .pixKeyId(pixKeyId)
                .build();
            ApiResponse<Void> response = apiInstance.putPixKeyDefaultWithHttpInfo(request);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
        } catch (ApiException e) {
            System.err.println("Exception when calling PixKeysApi#putPixKeyDefault");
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
| putPixKeyDefaultRequest | [**APIPutPixKeyDefaultRequest**](PixKeysApi.md#APIPutPixKeyDefaultRequest)|-|-|

### Return type


ApiResponse<Void>

### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | Sem corpo. |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **404** | Não encontrado, ou de outra conta. |  -  |
| **412** | Falta um passo antes desta operação. |  -  |
| **422** | Recusa de regra de negócio. |  -  |
| **500** | Erro interno do servidor. |  -  |
| **502** | O banco parceiro não respondeu ou recusou. |  -  |


<a id="APIPutPixKeyDefaultRequest"></a>
## APIPutPixKeyDefaultRequest
### Properties

|     Name      |    Type       | Description   |     Notes    |
| ------------- | ------------- | ------------- | -------------|
| **pixKeyId** | **String** | Identificador da chave (&#x60;id&#x60;), não o valor dela. | |


