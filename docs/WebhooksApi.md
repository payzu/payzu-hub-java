# WebhooksApi

All URIs are relative to *https://api.hub.payzu.com.br/api/v1*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**deleteWebhook**](WebhooksApi.md#deleteWebhook) | **DELETE** /transactions/webhooks/{webhookId} | Excluir endpoint de webhook |
| [**deleteWebhookWithHttpInfo**](WebhooksApi.md#deleteWebhookWithHttpInfo) | **DELETE** /transactions/webhooks/{webhookId} | Excluir endpoint de webhook |
| [**getCallbackSecret**](WebhooksApi.md#getCallbackSecret) | **GET** /transactions/callback-secret | Consultar segredo de callback |
| [**getCallbackSecretWithHttpInfo**](WebhooksApi.md#getCallbackSecretWithHttpInfo) | **GET** /transactions/callback-secret | Consultar segredo de callback |
| [**getWebhookDeliveries**](WebhooksApi.md#getWebhookDeliveries) | **GET** /transactions/webhooks/deliveries | Listar entregas de aviso |
| [**getWebhookDeliveriesWithHttpInfo**](WebhooksApi.md#getWebhookDeliveriesWithHttpInfo) | **GET** /transactions/webhooks/deliveries | Listar entregas de aviso |
| [**getWebhookDelivery**](WebhooksApi.md#getWebhookDelivery) | **GET** /transactions/webhooks/deliveries/{deliveryId} | Consultar entrega de aviso |
| [**getWebhookDeliveryWithHttpInfo**](WebhooksApi.md#getWebhookDeliveryWithHttpInfo) | **GET** /transactions/webhooks/deliveries/{deliveryId} | Consultar entrega de aviso |
| [**getWebhooks**](WebhooksApi.md#getWebhooks) | **GET** /transactions/webhooks | Listar endpoints de webhook |
| [**getWebhooksWithHttpInfo**](WebhooksApi.md#getWebhooksWithHttpInfo) | **GET** /transactions/webhooks | Listar endpoints de webhook |
| [**postCallbackSecret**](WebhooksApi.md#postCallbackSecret) | **POST** /transactions/callback-secret | Emitir segredo de callback |
| [**postCallbackSecretWithHttpInfo**](WebhooksApi.md#postCallbackSecretWithHttpInfo) | **POST** /transactions/callback-secret | Emitir segredo de callback |
| [**postCallbackSecretRotate**](WebhooksApi.md#postCallbackSecretRotate) | **POST** /transactions/callback-secret/rotate | Rotacionar segredo de callback |
| [**postCallbackSecretRotateWithHttpInfo**](WebhooksApi.md#postCallbackSecretRotateWithHttpInfo) | **POST** /transactions/callback-secret/rotate | Rotacionar segredo de callback |
| [**postWebhook**](WebhooksApi.md#postWebhook) | **POST** /transactions/webhooks | Cadastrar endpoint de webhook |
| [**postWebhookWithHttpInfo**](WebhooksApi.md#postWebhookWithHttpInfo) | **POST** /transactions/webhooks | Cadastrar endpoint de webhook |
| [**postWebhookDeliveryResend**](WebhooksApi.md#postWebhookDeliveryResend) | **POST** /transactions/webhooks/deliveries/{deliveryId}/resend | Reenviar entrega de aviso |
| [**postWebhookDeliveryResendWithHttpInfo**](WebhooksApi.md#postWebhookDeliveryResendWithHttpInfo) | **POST** /transactions/webhooks/deliveries/{deliveryId}/resend | Reenviar entrega de aviso |
| [**postWebhookRotateSecret**](WebhooksApi.md#postWebhookRotateSecret) | **POST** /transactions/webhooks/{webhookId}/rotate-secret | Rotacionar segredo de webhook |
| [**postWebhookRotateSecretWithHttpInfo**](WebhooksApi.md#postWebhookRotateSecretWithHttpInfo) | **POST** /transactions/webhooks/{webhookId}/rotate-secret | Rotacionar segredo de webhook |
| [**putWebhook**](WebhooksApi.md#putWebhook) | **PUT** /transactions/webhooks/{webhookId} | Alterar endpoint de webhook |
| [**putWebhookWithHttpInfo**](WebhooksApi.md#putWebhookWithHttpInfo) | **PUT** /transactions/webhooks/{webhookId} | Alterar endpoint de webhook |



## deleteWebhook

> void deleteWebhook(deleteWebhookRequest)

Excluir endpoint de webhook

Escopo: &#x60;WEBHOOK_WRITE&#x60;.  Exclui o endpoint. Endpoint com entrega registrada não pode ser excluído; desative com &#x60;isActive: false&#x60;.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.WebhooksApi;
import br.com.payzu.hub.api.WebhooksApi.*;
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

        WebhooksApi apiInstance = new WebhooksApi(defaultClient);
        String webhookId = "cmu6w1h0k000101s6ef34gh56"; // String | Identificador do endpoint.
        try {
            APIDeleteWebhookRequest request = APIDeleteWebhookRequest.newBuilder()
                .webhookId(webhookId)
                .build();
            apiInstance.deleteWebhook(request);
        } catch (ApiException e) {
            System.err.println("Exception when calling WebhooksApi#deleteWebhook");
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
| deleteWebhookRequest | [**APIDeleteWebhookRequest**](WebhooksApi.md#APIDeleteWebhookRequest)|-|-|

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
| **409** | Conflito com o estado atual. |  -  |
| **422** | Recusa de regra de negócio. |  -  |
| **500** | Erro interno do servidor. |  -  |

## deleteWebhookWithHttpInfo

> ApiResponse<Void> deleteWebhookWithHttpInfo(deleteWebhookRequest)

Excluir endpoint de webhook

Escopo: &#x60;WEBHOOK_WRITE&#x60;.  Exclui o endpoint. Endpoint com entrega registrada não pode ser excluído; desative com &#x60;isActive: false&#x60;.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.ApiResponse;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.WebhooksApi;
import br.com.payzu.hub.api.WebhooksApi.*;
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

        WebhooksApi apiInstance = new WebhooksApi(defaultClient);
        String webhookId = "cmu6w1h0k000101s6ef34gh56"; // String | Identificador do endpoint.
        try {
            APIDeleteWebhookRequest request = APIDeleteWebhookRequest.newBuilder()
                .webhookId(webhookId)
                .build();
            ApiResponse<Void> response = apiInstance.deleteWebhookWithHttpInfo(request);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
        } catch (ApiException e) {
            System.err.println("Exception when calling WebhooksApi#deleteWebhook");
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
| deleteWebhookRequest | [**APIDeleteWebhookRequest**](WebhooksApi.md#APIDeleteWebhookRequest)|-|-|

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
| **409** | Conflito com o estado atual. |  -  |
| **422** | Recusa de regra de negócio. |  -  |
| **500** | Erro interno do servidor. |  -  |


<a id="APIDeleteWebhookRequest"></a>
## APIDeleteWebhookRequest
### Properties

|     Name      |    Type       | Description   |     Notes    |
| ------------- | ------------- | ------------- | -------------|
| **webhookId** | **String** | Identificador do endpoint. | |



## getCallbackSecret

> CallbackSecretStatus getCallbackSecret()

Consultar segredo de callback

Escopo: &#x60;WEBHOOK_READ&#x60;.  Diz se a conta já tem segredo de callback. O valor não é devolvido.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.WebhooksApi;
import br.com.payzu.hub.api.WebhooksApi.*;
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

        WebhooksApi apiInstance = new WebhooksApi(defaultClient);
        try {
            CallbackSecretStatus result = apiInstance.getCallbackSecret();
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling WebhooksApi#getCallbackSecret");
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

[**CallbackSecretStatus**](CallbackSecretStatus.md)


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Situação do segredo. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **500** | Erro interno do servidor. |  -  |

## getCallbackSecretWithHttpInfo

> ApiResponse<CallbackSecretStatus> getCallbackSecretWithHttpInfo()

Consultar segredo de callback

Escopo: &#x60;WEBHOOK_READ&#x60;.  Diz se a conta já tem segredo de callback. O valor não é devolvido.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.ApiResponse;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.WebhooksApi;
import br.com.payzu.hub.api.WebhooksApi.*;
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

        WebhooksApi apiInstance = new WebhooksApi(defaultClient);
        try {
            ApiResponse<CallbackSecretStatus> response = apiInstance.getCallbackSecretWithHttpInfo();
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling WebhooksApi#getCallbackSecret");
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

ApiResponse<[**CallbackSecretStatus**](CallbackSecretStatus.md)>


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Situação do segredo. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **500** | Erro interno do servidor. |  -  |


## getWebhookDeliveries

> WebhookDeliveryList getWebhookDeliveries(getWebhookDeliveriesRequest)

Listar entregas de aviso

Escopo: &#x60;WEBHOOK_READ&#x60;.  Entregas dos avisos da conta, aos webhooks cadastrados e às &#x60;callbackUrl&#x60; das operações, da mais recente para a mais antiga, paginadas por cursor. Sem o corpo enviado nem a resposta do endpoint, que estão na consulta da entrega.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.WebhooksApi;
import br.com.payzu.hub.api.WebhooksApi.*;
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

        WebhooksApi apiInstance = new WebhooksApi(defaultClient);
        Long limit = 56L; // Long | Itens por página, de 1 a 100.
        String cursor = "cursor_example"; // String | `nextCursor` da página anterior.
        String webhookId = "webhookId_example"; // String | Só as entregas de um webhook cadastrado.
        String status = "PENDING"; // String | Estado da entrega.
        String event = "PAYMENT_CREATED"; // String | Evento avisado.
        try {
            APIGetWebhookDeliveriesRequest request = APIGetWebhookDeliveriesRequest.newBuilder()
                .limit(limit)
                .cursor(cursor)
                .webhookId(webhookId)
                .status(status)
                .event(event)
                .build();
            WebhookDeliveryList result = apiInstance.getWebhookDeliveries(request);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling WebhooksApi#getWebhookDeliveries");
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
| getWebhookDeliveriesRequest | [**APIGetWebhookDeliveriesRequest**](WebhooksApi.md#APIGetWebhookDeliveriesRequest)|-|-|

### Return type

[**WebhookDeliveryList**](WebhookDeliveryList.md)


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Página de entregas. |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **500** | Erro interno do servidor. |  -  |

## getWebhookDeliveriesWithHttpInfo

> ApiResponse<WebhookDeliveryList> getWebhookDeliveriesWithHttpInfo(getWebhookDeliveriesRequest)

Listar entregas de aviso

Escopo: &#x60;WEBHOOK_READ&#x60;.  Entregas dos avisos da conta, aos webhooks cadastrados e às &#x60;callbackUrl&#x60; das operações, da mais recente para a mais antiga, paginadas por cursor. Sem o corpo enviado nem a resposta do endpoint, que estão na consulta da entrega.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.ApiResponse;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.WebhooksApi;
import br.com.payzu.hub.api.WebhooksApi.*;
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

        WebhooksApi apiInstance = new WebhooksApi(defaultClient);
        Long limit = 56L; // Long | Itens por página, de 1 a 100.
        String cursor = "cursor_example"; // String | `nextCursor` da página anterior.
        String webhookId = "webhookId_example"; // String | Só as entregas de um webhook cadastrado.
        String status = "PENDING"; // String | Estado da entrega.
        String event = "PAYMENT_CREATED"; // String | Evento avisado.
        try {
            APIGetWebhookDeliveriesRequest request = APIGetWebhookDeliveriesRequest.newBuilder()
                .limit(limit)
                .cursor(cursor)
                .webhookId(webhookId)
                .status(status)
                .event(event)
                .build();
            ApiResponse<WebhookDeliveryList> response = apiInstance.getWebhookDeliveriesWithHttpInfo(request);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling WebhooksApi#getWebhookDeliveries");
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
| getWebhookDeliveriesRequest | [**APIGetWebhookDeliveriesRequest**](WebhooksApi.md#APIGetWebhookDeliveriesRequest)|-|-|

### Return type

ApiResponse<[**WebhookDeliveryList**](WebhookDeliveryList.md)>


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Página de entregas. |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **500** | Erro interno do servidor. |  -  |


<a id="APIGetWebhookDeliveriesRequest"></a>
## APIGetWebhookDeliveriesRequest
### Properties

|     Name      |    Type       | Description   |     Notes    |
| ------------- | ------------- | ------------- | -------------|
| **limit** | **Long** | Itens por página, de 1 a 100. | [optional] |
| **cursor** | **String** | &#x60;nextCursor&#x60; da página anterior. | [optional] |
| **webhookId** | **String** | Só as entregas de um webhook cadastrado. | [optional] |
| **status** | **String** | Estado da entrega. | [optional] [enum: PENDING, DELIVERED, FAILED, ABANDONED] |
| **event** | **String** | Evento avisado. | [optional] [enum: PAYMENT_CREATED, PAYMENT_PAID, PAYMENT_REFUNDED, PAYMENT_EXPIRED, WITHDRAW_CREATED, WITHDRAW_COMPLETED, WITHDRAW_FAILED, REFUND_COMPLETED, REFUND_FAILED, DEPOSIT_RECEIVED, INFRACTION_OPENED, INFRACTION_CLOSED, INFRACTION_DEADLINE, ACCOUNT_BLOCKED, ACCOUNT_UNBLOCKED, INTERNAL_TRANSFER_SENT, INTERNAL_TRANSFER_RECEIVED, WITHDRAW_REFUND_RECEIVED, DEPOSIT_RELEASED] |



## getWebhookDelivery

> WebhookDeliveryDetail getWebhookDelivery(getWebhookDeliveryRequest)

Consultar entrega de aviso

Escopo: &#x60;WEBHOOK_READ&#x60;.  Uma entrega, com o corpo enviado e o trecho da resposta do seu endpoint. Entrega de outra conta responde o mesmo &#x60;404&#x60; de uma inexistente.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.WebhooksApi;
import br.com.payzu.hub.api.WebhooksApi.*;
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

        WebhooksApi apiInstance = new WebhooksApi(defaultClient);
        String deliveryId = "cmu1r7x2k000701s6dlvr0007"; // String | Identificador da entrega, o `X-Payzu-Delivery` do aviso.
        try {
            APIGetWebhookDeliveryRequest request = APIGetWebhookDeliveryRequest.newBuilder()
                .deliveryId(deliveryId)
                .build();
            WebhookDeliveryDetail result = apiInstance.getWebhookDelivery(request);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling WebhooksApi#getWebhookDelivery");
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
| getWebhookDeliveryRequest | [**APIGetWebhookDeliveryRequest**](WebhooksApi.md#APIGetWebhookDeliveryRequest)|-|-|

### Return type

[**WebhookDeliveryDetail**](WebhookDeliveryDetail.md)


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Entrega. |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **404** | Não encontrado, ou de outra conta. |  -  |
| **500** | Erro interno do servidor. |  -  |

## getWebhookDeliveryWithHttpInfo

> ApiResponse<WebhookDeliveryDetail> getWebhookDeliveryWithHttpInfo(getWebhookDeliveryRequest)

Consultar entrega de aviso

Escopo: &#x60;WEBHOOK_READ&#x60;.  Uma entrega, com o corpo enviado e o trecho da resposta do seu endpoint. Entrega de outra conta responde o mesmo &#x60;404&#x60; de uma inexistente.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.ApiResponse;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.WebhooksApi;
import br.com.payzu.hub.api.WebhooksApi.*;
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

        WebhooksApi apiInstance = new WebhooksApi(defaultClient);
        String deliveryId = "cmu1r7x2k000701s6dlvr0007"; // String | Identificador da entrega, o `X-Payzu-Delivery` do aviso.
        try {
            APIGetWebhookDeliveryRequest request = APIGetWebhookDeliveryRequest.newBuilder()
                .deliveryId(deliveryId)
                .build();
            ApiResponse<WebhookDeliveryDetail> response = apiInstance.getWebhookDeliveryWithHttpInfo(request);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling WebhooksApi#getWebhookDelivery");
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
| getWebhookDeliveryRequest | [**APIGetWebhookDeliveryRequest**](WebhooksApi.md#APIGetWebhookDeliveryRequest)|-|-|

### Return type

ApiResponse<[**WebhookDeliveryDetail**](WebhookDeliveryDetail.md)>


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Entrega. |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **404** | Não encontrado, ou de outra conta. |  -  |
| **500** | Erro interno do servidor. |  -  |


<a id="APIGetWebhookDeliveryRequest"></a>
## APIGetWebhookDeliveryRequest
### Properties

|     Name      |    Type       | Description   |     Notes    |
| ------------- | ------------- | ------------- | -------------|
| **deliveryId** | **String** | Identificador da entrega, o &#x60;X-Payzu-Delivery&#x60; do aviso. | |



## getWebhooks

> List<Webhook> getWebhooks()

Listar endpoints de webhook

Escopo: &#x60;WEBHOOK_READ&#x60;.  Endpoints cadastrados na conta, do mais antigo para o mais novo. O segredo não é devolvido.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.WebhooksApi;
import br.com.payzu.hub.api.WebhooksApi.*;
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

        WebhooksApi apiInstance = new WebhooksApi(defaultClient);
        try {
            List<Webhook> result = apiInstance.getWebhooks();
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling WebhooksApi#getWebhooks");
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

[**List&lt;Webhook&gt;**](Webhook.md)


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Endpoints. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **500** | Erro interno do servidor. |  -  |

## getWebhooksWithHttpInfo

> ApiResponse<List<Webhook>> getWebhooksWithHttpInfo()

Listar endpoints de webhook

Escopo: &#x60;WEBHOOK_READ&#x60;.  Endpoints cadastrados na conta, do mais antigo para o mais novo. O segredo não é devolvido.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.ApiResponse;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.WebhooksApi;
import br.com.payzu.hub.api.WebhooksApi.*;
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

        WebhooksApi apiInstance = new WebhooksApi(defaultClient);
        try {
            ApiResponse<List<Webhook>> response = apiInstance.getWebhooksWithHttpInfo();
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling WebhooksApi#getWebhooks");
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

ApiResponse<[**List&lt;Webhook&gt;**](Webhook.md)>


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Endpoints. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **500** | Erro interno do servidor. |  -  |


## postCallbackSecret

> CallbackSecret postCallbackSecret()

Emitir segredo de callback

Escopo: &#x60;WEBHOOK_WRITE&#x60;.  Emite o segredo da conta que assina os avisos enviados à &#x60;callbackUrl&#x60; das operações. Sem ele, operação com &#x60;callbackUrl&#x60; é recusada. Já existindo segredo, responde &#x60;409&#x60;.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.WebhooksApi;
import br.com.payzu.hub.api.WebhooksApi.*;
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

        WebhooksApi apiInstance = new WebhooksApi(defaultClient);
        try {
            CallbackSecret result = apiInstance.postCallbackSecret();
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling WebhooksApi#postCallbackSecret");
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

[**CallbackSecret**](CallbackSecret.md)


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Segredo emitido. Só aparece nesta resposta. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **409** | Conflito com o estado atual. |  -  |
| **412** | Falta um passo antes desta operação. |  -  |
| **500** | Erro interno do servidor. |  -  |

## postCallbackSecretWithHttpInfo

> ApiResponse<CallbackSecret> postCallbackSecretWithHttpInfo()

Emitir segredo de callback

Escopo: &#x60;WEBHOOK_WRITE&#x60;.  Emite o segredo da conta que assina os avisos enviados à &#x60;callbackUrl&#x60; das operações. Sem ele, operação com &#x60;callbackUrl&#x60; é recusada. Já existindo segredo, responde &#x60;409&#x60;.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.ApiResponse;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.WebhooksApi;
import br.com.payzu.hub.api.WebhooksApi.*;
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

        WebhooksApi apiInstance = new WebhooksApi(defaultClient);
        try {
            ApiResponse<CallbackSecret> response = apiInstance.postCallbackSecretWithHttpInfo();
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling WebhooksApi#postCallbackSecret");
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

ApiResponse<[**CallbackSecret**](CallbackSecret.md)>


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Segredo emitido. Só aparece nesta resposta. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **409** | Conflito com o estado atual. |  -  |
| **412** | Falta um passo antes desta operação. |  -  |
| **500** | Erro interno do servidor. |  -  |


## postCallbackSecretRotate

> CallbackSecret postCallbackSecretRotate()

Rotacionar segredo de callback

Escopo: &#x60;WEBHOOK_WRITE&#x60;.  Gera um segredo de callback novo. O anterior para de valer na hora.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.WebhooksApi;
import br.com.payzu.hub.api.WebhooksApi.*;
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

        WebhooksApi apiInstance = new WebhooksApi(defaultClient);
        try {
            CallbackSecret result = apiInstance.postCallbackSecretRotate();
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling WebhooksApi#postCallbackSecretRotate");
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

[**CallbackSecret**](CallbackSecret.md)


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Segredo novo. Só aparece nesta resposta. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **412** | Falta um passo antes desta operação. |  -  |
| **500** | Erro interno do servidor. |  -  |

## postCallbackSecretRotateWithHttpInfo

> ApiResponse<CallbackSecret> postCallbackSecretRotateWithHttpInfo()

Rotacionar segredo de callback

Escopo: &#x60;WEBHOOK_WRITE&#x60;.  Gera um segredo de callback novo. O anterior para de valer na hora.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.ApiResponse;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.WebhooksApi;
import br.com.payzu.hub.api.WebhooksApi.*;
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

        WebhooksApi apiInstance = new WebhooksApi(defaultClient);
        try {
            ApiResponse<CallbackSecret> response = apiInstance.postCallbackSecretRotateWithHttpInfo();
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling WebhooksApi#postCallbackSecretRotate");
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

ApiResponse<[**CallbackSecret**](CallbackSecret.md)>


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Segredo novo. Só aparece nesta resposta. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **412** | Falta um passo antes desta operação. |  -  |
| **500** | Erro interno do servidor. |  -  |


## postWebhook

> WebhookCreated postWebhook(postWebhookRequest)

Cadastrar endpoint de webhook

Escopo: &#x60;WEBHOOK_WRITE&#x60;.  Cadastra um endpoint e devolve o segredo que assina os avisos. O segredo só aparece nesta resposta.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.WebhooksApi;
import br.com.payzu.hub.api.WebhooksApi.*;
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

        WebhooksApi apiInstance = new WebhooksApi(defaultClient);
        CreateWebhook createWebhook = new CreateWebhook(); // CreateWebhook | 
        try {
            APIPostWebhookRequest request = APIPostWebhookRequest.newBuilder()
                .createWebhook(createWebhook)
                .build();
            WebhookCreated result = apiInstance.postWebhook(request);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling WebhooksApi#postWebhook");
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
| postWebhookRequest | [**APIPostWebhookRequest**](WebhooksApi.md#APIPostWebhookRequest)|-|-|

### Return type

[**WebhookCreated**](WebhookCreated.md)


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Endpoint cadastrado. |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **409** | Conflito com o estado atual. |  -  |
| **412** | Falta um passo antes desta operação. |  -  |
| **413** | Corpo da requisição acima de 1 MiB. |  -  |
| **422** | Recusa de regra de negócio. |  -  |
| **500** | Erro interno do servidor. |  -  |

## postWebhookWithHttpInfo

> ApiResponse<WebhookCreated> postWebhookWithHttpInfo(postWebhookRequest)

Cadastrar endpoint de webhook

Escopo: &#x60;WEBHOOK_WRITE&#x60;.  Cadastra um endpoint e devolve o segredo que assina os avisos. O segredo só aparece nesta resposta.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.ApiResponse;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.WebhooksApi;
import br.com.payzu.hub.api.WebhooksApi.*;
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

        WebhooksApi apiInstance = new WebhooksApi(defaultClient);
        CreateWebhook createWebhook = new CreateWebhook(); // CreateWebhook | 
        try {
            APIPostWebhookRequest request = APIPostWebhookRequest.newBuilder()
                .createWebhook(createWebhook)
                .build();
            ApiResponse<WebhookCreated> response = apiInstance.postWebhookWithHttpInfo(request);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling WebhooksApi#postWebhook");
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
| postWebhookRequest | [**APIPostWebhookRequest**](WebhooksApi.md#APIPostWebhookRequest)|-|-|

### Return type

ApiResponse<[**WebhookCreated**](WebhookCreated.md)>


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Endpoint cadastrado. |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **409** | Conflito com o estado atual. |  -  |
| **412** | Falta um passo antes desta operação. |  -  |
| **413** | Corpo da requisição acima de 1 MiB. |  -  |
| **422** | Recusa de regra de negócio. |  -  |
| **500** | Erro interno do servidor. |  -  |


<a id="APIPostWebhookRequest"></a>
## APIPostWebhookRequest
### Properties

|     Name      |    Type       | Description   |     Notes    |
| ------------- | ------------- | ------------- | -------------|
| **createWebhook** | [**CreateWebhook**](CreateWebhook.md) |  | |



## postWebhookDeliveryResend

> WebhookDeliveryDetail postWebhookDeliveryResend(postWebhookDeliveryResendRequest)

Reenviar entrega de aviso

Escopo: &#x60;WEBHOOK_WRITE&#x60;.  Manda de novo o mesmo corpo, com o mesmo &#x60;X-Payzu-Delivery&#x60;, assinado com o segredo atual, e devolve a entrega já com o resultado desta tentativa. Uma entrega &#x60;DELIVERED&#x60; continua &#x60;DELIVERED&#x60; mesmo se o reenvio falhar. Cota: 20 reenvios por minuto por conta.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.WebhooksApi;
import br.com.payzu.hub.api.WebhooksApi.*;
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

        WebhooksApi apiInstance = new WebhooksApi(defaultClient);
        String deliveryId = "cmu1r7x2k000701s6dlvr0007"; // String | Identificador da entrega, o `X-Payzu-Delivery` do aviso.
        try {
            APIPostWebhookDeliveryResendRequest request = APIPostWebhookDeliveryResendRequest.newBuilder()
                .deliveryId(deliveryId)
                .build();
            WebhookDeliveryDetail result = apiInstance.postWebhookDeliveryResend(request);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling WebhooksApi#postWebhookDeliveryResend");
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
| postWebhookDeliveryResendRequest | [**APIPostWebhookDeliveryResendRequest**](WebhooksApi.md#APIPostWebhookDeliveryResendRequest)|-|-|

### Return type

[**WebhookDeliveryDetail**](WebhookDeliveryDetail.md)


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | A entrega relida, com o resultado do reenvio. |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **404** | Não encontrado, ou de outra conta. |  -  |
| **422** | Recusa de regra de negócio. |  -  |
| **429** | Cota de requisições excedida. |  * Retry-After - Segundos até poder repetir. <br>  |
| **500** | Erro interno do servidor. |  -  |
| **503** | Serviço de consulta ou limitador indisponível; nada foi feito. |  -  |

## postWebhookDeliveryResendWithHttpInfo

> ApiResponse<WebhookDeliveryDetail> postWebhookDeliveryResendWithHttpInfo(postWebhookDeliveryResendRequest)

Reenviar entrega de aviso

Escopo: &#x60;WEBHOOK_WRITE&#x60;.  Manda de novo o mesmo corpo, com o mesmo &#x60;X-Payzu-Delivery&#x60;, assinado com o segredo atual, e devolve a entrega já com o resultado desta tentativa. Uma entrega &#x60;DELIVERED&#x60; continua &#x60;DELIVERED&#x60; mesmo se o reenvio falhar. Cota: 20 reenvios por minuto por conta.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.ApiResponse;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.WebhooksApi;
import br.com.payzu.hub.api.WebhooksApi.*;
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

        WebhooksApi apiInstance = new WebhooksApi(defaultClient);
        String deliveryId = "cmu1r7x2k000701s6dlvr0007"; // String | Identificador da entrega, o `X-Payzu-Delivery` do aviso.
        try {
            APIPostWebhookDeliveryResendRequest request = APIPostWebhookDeliveryResendRequest.newBuilder()
                .deliveryId(deliveryId)
                .build();
            ApiResponse<WebhookDeliveryDetail> response = apiInstance.postWebhookDeliveryResendWithHttpInfo(request);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling WebhooksApi#postWebhookDeliveryResend");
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
| postWebhookDeliveryResendRequest | [**APIPostWebhookDeliveryResendRequest**](WebhooksApi.md#APIPostWebhookDeliveryResendRequest)|-|-|

### Return type

ApiResponse<[**WebhookDeliveryDetail**](WebhookDeliveryDetail.md)>


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | A entrega relida, com o resultado do reenvio. |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **404** | Não encontrado, ou de outra conta. |  -  |
| **422** | Recusa de regra de negócio. |  -  |
| **429** | Cota de requisições excedida. |  * Retry-After - Segundos até poder repetir. <br>  |
| **500** | Erro interno do servidor. |  -  |
| **503** | Serviço de consulta ou limitador indisponível; nada foi feito. |  -  |


<a id="APIPostWebhookDeliveryResendRequest"></a>
## APIPostWebhookDeliveryResendRequest
### Properties

|     Name      |    Type       | Description   |     Notes    |
| ------------- | ------------- | ------------- | -------------|
| **deliveryId** | **String** | Identificador da entrega, o &#x60;X-Payzu-Delivery&#x60; do aviso. | |



## postWebhookRotateSecret

> WebhookSecretRotated postWebhookRotateSecret(postWebhookRotateSecretRequest)

Rotacionar segredo de webhook

Escopo: &#x60;WEBHOOK_WRITE&#x60;.  Gera um segredo novo para o endpoint e o devolve só nesta resposta. O segredo anterior segue assinando os avisos por 24 horas, em &#x60;X-Payzu-Signature-Previous&#x60;. Rotacionar de novo nesse prazo, ou trocar a URL do endpoint, encerra na hora a validade do anterior.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.WebhooksApi;
import br.com.payzu.hub.api.WebhooksApi.*;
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

        WebhooksApi apiInstance = new WebhooksApi(defaultClient);
        String webhookId = "cmu6w1h0k000101s6ef34gh56"; // String | Identificador do endpoint.
        try {
            APIPostWebhookRotateSecretRequest request = APIPostWebhookRotateSecretRequest.newBuilder()
                .webhookId(webhookId)
                .build();
            WebhookSecretRotated result = apiInstance.postWebhookRotateSecret(request);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling WebhooksApi#postWebhookRotateSecret");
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
| postWebhookRotateSecretRequest | [**APIPostWebhookRotateSecretRequest**](WebhooksApi.md#APIPostWebhookRotateSecretRequest)|-|-|

### Return type

[**WebhookSecretRotated**](WebhookSecretRotated.md)


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Endpoint com o segredo novo. O segredo só aparece nesta resposta. |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **404** | Não encontrado, ou de outra conta. |  -  |
| **412** | Falta um passo antes desta operação. |  -  |
| **413** | Corpo da requisição acima de 1 MiB. |  -  |
| **422** | Recusa de regra de negócio. |  -  |
| **500** | Erro interno do servidor. |  -  |

## postWebhookRotateSecretWithHttpInfo

> ApiResponse<WebhookSecretRotated> postWebhookRotateSecretWithHttpInfo(postWebhookRotateSecretRequest)

Rotacionar segredo de webhook

Escopo: &#x60;WEBHOOK_WRITE&#x60;.  Gera um segredo novo para o endpoint e o devolve só nesta resposta. O segredo anterior segue assinando os avisos por 24 horas, em &#x60;X-Payzu-Signature-Previous&#x60;. Rotacionar de novo nesse prazo, ou trocar a URL do endpoint, encerra na hora a validade do anterior.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.ApiResponse;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.WebhooksApi;
import br.com.payzu.hub.api.WebhooksApi.*;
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

        WebhooksApi apiInstance = new WebhooksApi(defaultClient);
        String webhookId = "cmu6w1h0k000101s6ef34gh56"; // String | Identificador do endpoint.
        try {
            APIPostWebhookRotateSecretRequest request = APIPostWebhookRotateSecretRequest.newBuilder()
                .webhookId(webhookId)
                .build();
            ApiResponse<WebhookSecretRotated> response = apiInstance.postWebhookRotateSecretWithHttpInfo(request);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling WebhooksApi#postWebhookRotateSecret");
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
| postWebhookRotateSecretRequest | [**APIPostWebhookRotateSecretRequest**](WebhooksApi.md#APIPostWebhookRotateSecretRequest)|-|-|

### Return type

ApiResponse<[**WebhookSecretRotated**](WebhookSecretRotated.md)>


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Endpoint com o segredo novo. O segredo só aparece nesta resposta. |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **404** | Não encontrado, ou de outra conta. |  -  |
| **412** | Falta um passo antes desta operação. |  -  |
| **413** | Corpo da requisição acima de 1 MiB. |  -  |
| **422** | Recusa de regra de negócio. |  -  |
| **500** | Erro interno do servidor. |  -  |


<a id="APIPostWebhookRotateSecretRequest"></a>
## APIPostWebhookRotateSecretRequest
### Properties

|     Name      |    Type       | Description   |     Notes    |
| ------------- | ------------- | ------------- | -------------|
| **webhookId** | **String** | Identificador do endpoint. | |



## putWebhook

> Webhook putWebhook(putWebhookRequest)

Alterar endpoint de webhook

Escopo: &#x60;WEBHOOK_WRITE&#x60;.  Altera a URL, os eventos ou o estado do endpoint. Envie ao menos um campo. &#x60;isActive: false&#x60; para os avisos ao endpoint na hora.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.WebhooksApi;
import br.com.payzu.hub.api.WebhooksApi.*;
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

        WebhooksApi apiInstance = new WebhooksApi(defaultClient);
        String webhookId = "cmu6w1h0k000101s6ef34gh56"; // String | Identificador do endpoint.
        UpdateWebhook updateWebhook = new UpdateWebhook(); // UpdateWebhook | 
        try {
            APIPutWebhookRequest request = APIPutWebhookRequest.newBuilder()
                .webhookId(webhookId)
                .updateWebhook(updateWebhook)
                .build();
            Webhook result = apiInstance.putWebhook(request);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling WebhooksApi#putWebhook");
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
| putWebhookRequest | [**APIPutWebhookRequest**](WebhooksApi.md#APIPutWebhookRequest)|-|-|

### Return type

[**Webhook**](Webhook.md)


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Endpoint alterado. |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **404** | Não encontrado, ou de outra conta. |  -  |
| **409** | Conflito com o estado atual. |  -  |
| **412** | Falta um passo antes desta operação. |  -  |
| **413** | Corpo da requisição acima de 1 MiB. |  -  |
| **422** | Recusa de regra de negócio. |  -  |
| **500** | Erro interno do servidor. |  -  |

## putWebhookWithHttpInfo

> ApiResponse<Webhook> putWebhookWithHttpInfo(putWebhookRequest)

Alterar endpoint de webhook

Escopo: &#x60;WEBHOOK_WRITE&#x60;.  Altera a URL, os eventos ou o estado do endpoint. Envie ao menos um campo. &#x60;isActive: false&#x60; para os avisos ao endpoint na hora.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.ApiResponse;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.WebhooksApi;
import br.com.payzu.hub.api.WebhooksApi.*;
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

        WebhooksApi apiInstance = new WebhooksApi(defaultClient);
        String webhookId = "cmu6w1h0k000101s6ef34gh56"; // String | Identificador do endpoint.
        UpdateWebhook updateWebhook = new UpdateWebhook(); // UpdateWebhook | 
        try {
            APIPutWebhookRequest request = APIPutWebhookRequest.newBuilder()
                .webhookId(webhookId)
                .updateWebhook(updateWebhook)
                .build();
            ApiResponse<Webhook> response = apiInstance.putWebhookWithHttpInfo(request);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling WebhooksApi#putWebhook");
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
| putWebhookRequest | [**APIPutWebhookRequest**](WebhooksApi.md#APIPutWebhookRequest)|-|-|

### Return type

ApiResponse<[**Webhook**](Webhook.md)>


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Endpoint alterado. |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **404** | Não encontrado, ou de outra conta. |  -  |
| **409** | Conflito com o estado atual. |  -  |
| **412** | Falta um passo antes desta operação. |  -  |
| **413** | Corpo da requisição acima de 1 MiB. |  -  |
| **422** | Recusa de regra de negócio. |  -  |
| **500** | Erro interno do servidor. |  -  |


<a id="APIPutWebhookRequest"></a>
## APIPutWebhookRequest
### Properties

|     Name      |    Type       | Description   |     Notes    |
| ------------- | ------------- | ------------- | -------------|
| **webhookId** | **String** | Identificador do endpoint. | |
| **updateWebhook** | [**UpdateWebhook**](UpdateWebhook.md) |  | |


