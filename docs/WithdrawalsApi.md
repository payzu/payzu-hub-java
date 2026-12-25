# WithdrawalsApi

All URIs are relative to *https://api.hub.payzu.com.br/api/v1*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**getWithdraw**](WithdrawalsApi.md#getWithdraw) | **GET** /transactions/withdraw/{withdrawId} | Consultar saque |
| [**getWithdrawWithHttpInfo**](WithdrawalsApi.md#getWithdrawWithHttpInfo) | **GET** /transactions/withdraw/{withdrawId} | Consultar saque |
| [**getWithdrawReceipt**](WithdrawalsApi.md#getWithdrawReceipt) | **GET** /transactions/withdraw/{withdrawId}/receipt | Comprovante do saque |
| [**getWithdrawReceiptWithHttpInfo**](WithdrawalsApi.md#getWithdrawReceiptWithHttpInfo) | **GET** /transactions/withdraw/{withdrawId}/receipt | Comprovante do saque |
| [**getWithdraws**](WithdrawalsApi.md#getWithdraws) | **GET** /transactions/withdraw | Listar saques |
| [**getWithdrawsWithHttpInfo**](WithdrawalsApi.md#getWithdrawsWithHttpInfo) | **GET** /transactions/withdraw | Listar saques |
| [**postWithdraw**](WithdrawalsApi.md#postWithdraw) | **POST** /transactions/withdraw | Sacar para chave Pix |
| [**postWithdrawWithHttpInfo**](WithdrawalsApi.md#postWithdrawWithHttpInfo) | **POST** /transactions/withdraw | Sacar para chave Pix |



## getWithdraw

> WithdrawDetail getWithdraw(getWithdrawRequest)

Consultar saque

Escopo: &#x60;WITHDRAW_READ&#x60;.  Saque ou pagamento de QR Code, com o ciclo completo. Aceita o &#x60;id&#x60; do saque e o &#x60;withdrawId&#x60; dos webhooks.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.WithdrawalsApi;
import br.com.payzu.hub.api.WithdrawalsApi.*;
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

        WithdrawalsApi apiInstance = new WithdrawalsApi(defaultClient);
        String withdrawId = "P20261005114011R4D8TN2WQZC127431"; // String | Identificador do saque ou do pagamento de QR Code.
        try {
            APIGetWithdrawRequest request = APIGetWithdrawRequest.newBuilder()
                .withdrawId(withdrawId)
                .build();
            WithdrawDetail result = apiInstance.getWithdraw(request);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling WithdrawalsApi#getWithdraw");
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
| getWithdrawRequest | [**APIGetWithdrawRequest**](WithdrawalsApi.md#APIGetWithdrawRequest)|-|-|

### Return type

[**WithdrawDetail**](WithdrawDetail.md)


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Saque. |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **404** | Não encontrado, ou de outra conta. |  -  |
| **500** | Erro interno do servidor. |  -  |

## getWithdrawWithHttpInfo

> ApiResponse<WithdrawDetail> getWithdrawWithHttpInfo(getWithdrawRequest)

Consultar saque

Escopo: &#x60;WITHDRAW_READ&#x60;.  Saque ou pagamento de QR Code, com o ciclo completo. Aceita o &#x60;id&#x60; do saque e o &#x60;withdrawId&#x60; dos webhooks.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.ApiResponse;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.WithdrawalsApi;
import br.com.payzu.hub.api.WithdrawalsApi.*;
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

        WithdrawalsApi apiInstance = new WithdrawalsApi(defaultClient);
        String withdrawId = "P20261005114011R4D8TN2WQZC127431"; // String | Identificador do saque ou do pagamento de QR Code.
        try {
            APIGetWithdrawRequest request = APIGetWithdrawRequest.newBuilder()
                .withdrawId(withdrawId)
                .build();
            ApiResponse<WithdrawDetail> response = apiInstance.getWithdrawWithHttpInfo(request);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling WithdrawalsApi#getWithdraw");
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
| getWithdrawRequest | [**APIGetWithdrawRequest**](WithdrawalsApi.md#APIGetWithdrawRequest)|-|-|

### Return type

ApiResponse<[**WithdrawDetail**](WithdrawDetail.md)>


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Saque. |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **404** | Não encontrado, ou de outra conta. |  -  |
| **500** | Erro interno do servidor. |  -  |


<a id="APIGetWithdrawRequest"></a>
## APIGetWithdrawRequest
### Properties

|     Name      |    Type       | Description   |     Notes    |
| ------------- | ------------- | ------------- | -------------|
| **withdrawId** | **String** | Identificador do saque ou do pagamento de QR Code. | |



## getWithdrawReceipt

> Receipt getWithdrawReceipt(getWithdrawReceiptRequest)

Comprovante do saque

Escopo: &#x60;WITHDRAW_READ&#x60;.  PDF do comprovante, em base64. Só para saque &#x60;CONFIRMED&#x60;.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.WithdrawalsApi;
import br.com.payzu.hub.api.WithdrawalsApi.*;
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

        WithdrawalsApi apiInstance = new WithdrawalsApi(defaultClient);
        String withdrawId = "P20261005114011R4D8TN2WQZC127431"; // String | Identificador do saque ou do pagamento de QR Code.
        try {
            APIGetWithdrawReceiptRequest request = APIGetWithdrawReceiptRequest.newBuilder()
                .withdrawId(withdrawId)
                .build();
            Receipt result = apiInstance.getWithdrawReceipt(request);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling WithdrawalsApi#getWithdrawReceipt");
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
| getWithdrawReceiptRequest | [**APIGetWithdrawReceiptRequest**](WithdrawalsApi.md#APIGetWithdrawReceiptRequest)|-|-|

### Return type

[**Receipt**](Receipt.md)


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Comprovante. |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **404** | Não encontrado, ou de outra conta. |  -  |
| **422** | Recusa de regra de negócio. |  -  |
| **500** | Erro interno do servidor. |  -  |

## getWithdrawReceiptWithHttpInfo

> ApiResponse<Receipt> getWithdrawReceiptWithHttpInfo(getWithdrawReceiptRequest)

Comprovante do saque

Escopo: &#x60;WITHDRAW_READ&#x60;.  PDF do comprovante, em base64. Só para saque &#x60;CONFIRMED&#x60;.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.ApiResponse;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.WithdrawalsApi;
import br.com.payzu.hub.api.WithdrawalsApi.*;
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

        WithdrawalsApi apiInstance = new WithdrawalsApi(defaultClient);
        String withdrawId = "P20261005114011R4D8TN2WQZC127431"; // String | Identificador do saque ou do pagamento de QR Code.
        try {
            APIGetWithdrawReceiptRequest request = APIGetWithdrawReceiptRequest.newBuilder()
                .withdrawId(withdrawId)
                .build();
            ApiResponse<Receipt> response = apiInstance.getWithdrawReceiptWithHttpInfo(request);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling WithdrawalsApi#getWithdrawReceipt");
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
| getWithdrawReceiptRequest | [**APIGetWithdrawReceiptRequest**](WithdrawalsApi.md#APIGetWithdrawReceiptRequest)|-|-|

### Return type

ApiResponse<[**Receipt**](Receipt.md)>


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Comprovante. |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **404** | Não encontrado, ou de outra conta. |  -  |
| **422** | Recusa de regra de negócio. |  -  |
| **500** | Erro interno do servidor. |  -  |


<a id="APIGetWithdrawReceiptRequest"></a>
## APIGetWithdrawReceiptRequest
### Properties

|     Name      |    Type       | Description   |     Notes    |
| ------------- | ------------- | ------------- | -------------|
| **withdrawId** | **String** | Identificador do saque ou do pagamento de QR Code. | |



## getWithdraws

> WithdrawList getWithdraws(getWithdrawsRequest)

Listar saques

Escopo: &#x60;WITHDRAW_READ&#x60;.  Saques e pagamentos de QR Code da conta, do mais recente para o mais antigo, paginados por cursor. A chave de destino vem mascarada.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.WithdrawalsApi;
import br.com.payzu.hub.api.WithdrawalsApi.*;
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

        WithdrawalsApi apiInstance = new WithdrawalsApi(defaultClient);
        Long limit = 56L; // Long | Itens por página, de 1 a 100.
        String cursor = "cursor_example"; // String | `nextCursor` da página anterior.
        String status = "PROCESSING"; // String | Estado da operação: `PROCESSING`, `CONFIRMED` ou `FAILED`.
        String dateFrom = "dateFrom_example"; // String | Início do período, sobre a data de criação. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília.
        String dateTo = "dateTo_example"; // String | Fim do período, sobre a data de criação. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília.
        String endToEndId = "endToEndId_example"; // String | Identificador end-to-end do Pix, exato.
        String dateField = "createdAt"; // String | A data que o período (`dateFrom`/`dateTo`) e a ordem usam: `createdAt` (padrão), o pedido; ou `confirmedAt`, a chegada do dinheiro ao destino. Com `confirmedAt` só vêm saques confirmados, mesmo sem período: o que falhou ou ainda está a caminho não tem a data.
        String sortDirection = "asc"; // String | O sentido da ordem pela data da lista: `desc` (padrão) do mais recente para o mais antigo, `asc` do mais antigo para o mais recente. O desempate é pelo identificador, no mesmo sentido.
        try {
            APIGetWithdrawsRequest request = APIGetWithdrawsRequest.newBuilder()
                .limit(limit)
                .cursor(cursor)
                .status(status)
                .dateFrom(dateFrom)
                .dateTo(dateTo)
                .endToEndId(endToEndId)
                .dateField(dateField)
                .sortDirection(sortDirection)
                .build();
            WithdrawList result = apiInstance.getWithdraws(request);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling WithdrawalsApi#getWithdraws");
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
| getWithdrawsRequest | [**APIGetWithdrawsRequest**](WithdrawalsApi.md#APIGetWithdrawsRequest)|-|-|

### Return type

[**WithdrawList**](WithdrawList.md)


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Página de saques. |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **500** | Erro interno do servidor. |  -  |

## getWithdrawsWithHttpInfo

> ApiResponse<WithdrawList> getWithdrawsWithHttpInfo(getWithdrawsRequest)

Listar saques

Escopo: &#x60;WITHDRAW_READ&#x60;.  Saques e pagamentos de QR Code da conta, do mais recente para o mais antigo, paginados por cursor. A chave de destino vem mascarada.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.ApiResponse;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.WithdrawalsApi;
import br.com.payzu.hub.api.WithdrawalsApi.*;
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

        WithdrawalsApi apiInstance = new WithdrawalsApi(defaultClient);
        Long limit = 56L; // Long | Itens por página, de 1 a 100.
        String cursor = "cursor_example"; // String | `nextCursor` da página anterior.
        String status = "PROCESSING"; // String | Estado da operação: `PROCESSING`, `CONFIRMED` ou `FAILED`.
        String dateFrom = "dateFrom_example"; // String | Início do período, sobre a data de criação. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília.
        String dateTo = "dateTo_example"; // String | Fim do período, sobre a data de criação. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília.
        String endToEndId = "endToEndId_example"; // String | Identificador end-to-end do Pix, exato.
        String dateField = "createdAt"; // String | A data que o período (`dateFrom`/`dateTo`) e a ordem usam: `createdAt` (padrão), o pedido; ou `confirmedAt`, a chegada do dinheiro ao destino. Com `confirmedAt` só vêm saques confirmados, mesmo sem período: o que falhou ou ainda está a caminho não tem a data.
        String sortDirection = "asc"; // String | O sentido da ordem pela data da lista: `desc` (padrão) do mais recente para o mais antigo, `asc` do mais antigo para o mais recente. O desempate é pelo identificador, no mesmo sentido.
        try {
            APIGetWithdrawsRequest request = APIGetWithdrawsRequest.newBuilder()
                .limit(limit)
                .cursor(cursor)
                .status(status)
                .dateFrom(dateFrom)
                .dateTo(dateTo)
                .endToEndId(endToEndId)
                .dateField(dateField)
                .sortDirection(sortDirection)
                .build();
            ApiResponse<WithdrawList> response = apiInstance.getWithdrawsWithHttpInfo(request);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling WithdrawalsApi#getWithdraws");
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
| getWithdrawsRequest | [**APIGetWithdrawsRequest**](WithdrawalsApi.md#APIGetWithdrawsRequest)|-|-|

### Return type

ApiResponse<[**WithdrawList**](WithdrawList.md)>


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Página de saques. |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **500** | Erro interno do servidor. |  -  |


<a id="APIGetWithdrawsRequest"></a>
## APIGetWithdrawsRequest
### Properties

|     Name      |    Type       | Description   |     Notes    |
| ------------- | ------------- | ------------- | -------------|
| **limit** | **Long** | Itens por página, de 1 a 100. | [optional] |
| **cursor** | **String** | &#x60;nextCursor&#x60; da página anterior. | [optional] |
| **status** | **String** | Estado da operação: &#x60;PROCESSING&#x60;, &#x60;CONFIRMED&#x60; ou &#x60;FAILED&#x60;. | [optional] [enum: PROCESSING, CONFIRMED, FAILED] |
| **dateFrom** | **String** | Início do período, sobre a data de criação. ISO 8601 ou &#x60;AAAA-MM-DD&#x60;; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. | [optional] |
| **dateTo** | **String** | Fim do período, sobre a data de criação. ISO 8601 ou &#x60;AAAA-MM-DD&#x60;; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. | [optional] |
| **endToEndId** | **String** | Identificador end-to-end do Pix, exato. | [optional] |
| **dateField** | **String** | A data que o período (&#x60;dateFrom&#x60;/&#x60;dateTo&#x60;) e a ordem usam: &#x60;createdAt&#x60; (padrão), o pedido; ou &#x60;confirmedAt&#x60;, a chegada do dinheiro ao destino. Com &#x60;confirmedAt&#x60; só vêm saques confirmados, mesmo sem período: o que falhou ou ainda está a caminho não tem a data. | [optional] [enum: createdAt, confirmedAt] |
| **sortDirection** | **String** | O sentido da ordem pela data da lista: &#x60;desc&#x60; (padrão) do mais recente para o mais antigo, &#x60;asc&#x60; do mais antigo para o mais recente. O desempate é pelo identificador, no mesmo sentido. | [optional] [enum: asc, desc] |



## postWithdraw

> Withdraw postWithdraw(postWithdrawRequest)

Sacar para chave Pix

Escopo: &#x60;WITHDRAW&#x60;.  Envia dinheiro da conta para uma chave Pix. &#x60;amount&#x60; é o que chega; a tarifa é somada por cima e debitada junto. A resposta &#x60;201&#x60; não é dinheiro entregue: a confirmação vem pelo webhook &#x60;WITHDRAW_COMPLETED&#x60; e a falha por &#x60;WITHDRAW_FAILED&#x60;. Cota: 5 por minuto por credencial e 10 por conta, somados com pagamento de QR Code e estorno.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.WithdrawalsApi;
import br.com.payzu.hub.api.WithdrawalsApi.*;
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

        WithdrawalsApi apiInstance = new WithdrawalsApi(defaultClient);
        CreateWithdraw createWithdraw = new CreateWithdraw(); // CreateWithdraw | 
        String idempotencyKey = "3d6f0a2b-9c1e-4f7a-8b5d-2e4c6a8f0b1d"; // String | Valor único por operação, de 1 a 255 caracteres ASCII visíveis, sem espaço. Repetir a chave com o mesmo valor e destino retorna a operação original; com outro valor ou destino, `409`. `comment`, `callbackUrl`, `externalRef` e `metadata` ficam fora da comparação. Vale por conta, sem expiração. Sem a chave, o pedido ainda é aceito, e a resposta traz `Deprecation` e `Sunset`; a partir de 1º de fevereiro de 2027, sem ela a resposta é `400 WITHDRAW_MISSING_IDEMPOTENCY_KEY`. Se a operação da chave foi recusada, a repetição responde `409 WITHDRAW_ALREADY_REFUSED`, e tentar de novo pede outra chave.
        try {
            APIPostWithdrawRequest request = APIPostWithdrawRequest.newBuilder()
                .createWithdraw(createWithdraw)
                .idempotencyKey(idempotencyKey)
                .build();
            Withdraw result = apiInstance.postWithdraw(request);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling WithdrawalsApi#postWithdraw");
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
| postWithdrawRequest | [**APIPostWithdrawRequest**](WithdrawalsApi.md#APIPostWithdrawRequest)|-|-|

### Return type

[**Withdraw**](Withdraw.md)


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Saque registrado. Com a mesma &#x60;Idempotency-Key&#x60; e os mesmos dados, o saque existente, no estado atual. |  * Idempotent-Replayed - &#x60;true&#x60; quando a resposta é a repetição de uma operação que a mesma &#x60;Idempotency-Key&#x60; já tinha criado; o status não muda. Ausente quando a operação nasceu agora. <br>  * Deprecation - Só quando o pedido veio sem &#x60;Idempotency-Key&#x60; (RFC 9745): pedir sem a chave está descontinuado. Valor fixo, &#x60;@1796094000&#x60;. <br>  * Sunset - Só quando o pedido veio sem &#x60;Idempotency-Key&#x60; (RFC 8594): a partir desta data, o pedido sem a chave é &#x60;400&#x60;. Valor fixo, &#x60;Mon, 01 Feb 2027 03:00:00 GMT&#x60;. <br>  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **409** | Conflito com o estado atual. |  -  |
| **412** | Falta um passo antes desta operação. |  -  |
| **413** | Corpo da requisição acima de 1 MiB. |  -  |
| **422** | Recusa de regra de negócio. |  -  |
| **429** | Cota de requisições excedida. |  * Retry-After - Segundos até poder repetir. <br>  |
| **500** | Erro interno do servidor. |  -  |
| **502** | O banco parceiro não respondeu ou recusou. |  -  |
| **503** | Serviço de consulta ou limitador indisponível; nada foi feito. |  -  |

## postWithdrawWithHttpInfo

> ApiResponse<Withdraw> postWithdrawWithHttpInfo(postWithdrawRequest)

Sacar para chave Pix

Escopo: &#x60;WITHDRAW&#x60;.  Envia dinheiro da conta para uma chave Pix. &#x60;amount&#x60; é o que chega; a tarifa é somada por cima e debitada junto. A resposta &#x60;201&#x60; não é dinheiro entregue: a confirmação vem pelo webhook &#x60;WITHDRAW_COMPLETED&#x60; e a falha por &#x60;WITHDRAW_FAILED&#x60;. Cota: 5 por minuto por credencial e 10 por conta, somados com pagamento de QR Code e estorno.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.ApiResponse;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.WithdrawalsApi;
import br.com.payzu.hub.api.WithdrawalsApi.*;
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

        WithdrawalsApi apiInstance = new WithdrawalsApi(defaultClient);
        CreateWithdraw createWithdraw = new CreateWithdraw(); // CreateWithdraw | 
        String idempotencyKey = "3d6f0a2b-9c1e-4f7a-8b5d-2e4c6a8f0b1d"; // String | Valor único por operação, de 1 a 255 caracteres ASCII visíveis, sem espaço. Repetir a chave com o mesmo valor e destino retorna a operação original; com outro valor ou destino, `409`. `comment`, `callbackUrl`, `externalRef` e `metadata` ficam fora da comparação. Vale por conta, sem expiração. Sem a chave, o pedido ainda é aceito, e a resposta traz `Deprecation` e `Sunset`; a partir de 1º de fevereiro de 2027, sem ela a resposta é `400 WITHDRAW_MISSING_IDEMPOTENCY_KEY`. Se a operação da chave foi recusada, a repetição responde `409 WITHDRAW_ALREADY_REFUSED`, e tentar de novo pede outra chave.
        try {
            APIPostWithdrawRequest request = APIPostWithdrawRequest.newBuilder()
                .createWithdraw(createWithdraw)
                .idempotencyKey(idempotencyKey)
                .build();
            ApiResponse<Withdraw> response = apiInstance.postWithdrawWithHttpInfo(request);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling WithdrawalsApi#postWithdraw");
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
| postWithdrawRequest | [**APIPostWithdrawRequest**](WithdrawalsApi.md#APIPostWithdrawRequest)|-|-|

### Return type

ApiResponse<[**Withdraw**](Withdraw.md)>


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Saque registrado. Com a mesma &#x60;Idempotency-Key&#x60; e os mesmos dados, o saque existente, no estado atual. |  * Idempotent-Replayed - &#x60;true&#x60; quando a resposta é a repetição de uma operação que a mesma &#x60;Idempotency-Key&#x60; já tinha criado; o status não muda. Ausente quando a operação nasceu agora. <br>  * Deprecation - Só quando o pedido veio sem &#x60;Idempotency-Key&#x60; (RFC 9745): pedir sem a chave está descontinuado. Valor fixo, &#x60;@1796094000&#x60;. <br>  * Sunset - Só quando o pedido veio sem &#x60;Idempotency-Key&#x60; (RFC 8594): a partir desta data, o pedido sem a chave é &#x60;400&#x60;. Valor fixo, &#x60;Mon, 01 Feb 2027 03:00:00 GMT&#x60;. <br>  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **409** | Conflito com o estado atual. |  -  |
| **412** | Falta um passo antes desta operação. |  -  |
| **413** | Corpo da requisição acima de 1 MiB. |  -  |
| **422** | Recusa de regra de negócio. |  -  |
| **429** | Cota de requisições excedida. |  * Retry-After - Segundos até poder repetir. <br>  |
| **500** | Erro interno do servidor. |  -  |
| **502** | O banco parceiro não respondeu ou recusou. |  -  |
| **503** | Serviço de consulta ou limitador indisponível; nada foi feito. |  -  |


<a id="APIPostWithdrawRequest"></a>
## APIPostWithdrawRequest
### Properties

|     Name      |    Type       | Description   |     Notes    |
| ------------- | ------------- | ------------- | -------------|
| **createWithdraw** | [**CreateWithdraw**](CreateWithdraw.md) |  | |
| **idempotencyKey** | **String** | Valor único por operação, de 1 a 255 caracteres ASCII visíveis, sem espaço. Repetir a chave com o mesmo valor e destino retorna a operação original; com outro valor ou destino, &#x60;409&#x60;. &#x60;comment&#x60;, &#x60;callbackUrl&#x60;, &#x60;externalRef&#x60; e &#x60;metadata&#x60; ficam fora da comparação. Vale por conta, sem expiração. Sem a chave, o pedido ainda é aceito, e a resposta traz &#x60;Deprecation&#x60; e &#x60;Sunset&#x60;; a partir de 1º de fevereiro de 2027, sem ela a resposta é &#x60;400 WITHDRAW_MISSING_IDEMPOTENCY_KEY&#x60;. Se a operação da chave foi recusada, a repetição responde &#x60;409 WITHDRAW_ALREADY_REFUSED&#x60;, e tentar de novo pede outra chave. | [optional] |


