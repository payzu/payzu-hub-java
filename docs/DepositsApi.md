# DepositsApi

All URIs are relative to *https://api.hub.payzu.com.br/api/v1*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**getDeposit**](DepositsApi.md#getDeposit) | **GET** /transactions/deposit/{depositId} | Consultar depósito |
| [**getDepositWithHttpInfo**](DepositsApi.md#getDepositWithHttpInfo) | **GET** /transactions/deposit/{depositId} | Consultar depósito |
| [**getDepositReceipt**](DepositsApi.md#getDepositReceipt) | **GET** /transactions/deposit/{depositId}/receipt | Comprovante do depósito |
| [**getDepositReceiptWithHttpInfo**](DepositsApi.md#getDepositReceiptWithHttpInfo) | **GET** /transactions/deposit/{depositId}/receipt | Comprovante do depósito |
| [**getDeposits**](DepositsApi.md#getDeposits) | **GET** /transactions/deposit | Listar depósitos |
| [**getDepositsWithHttpInfo**](DepositsApi.md#getDepositsWithHttpInfo) | **GET** /transactions/deposit | Listar depósitos |
| [**postDepositRefund**](DepositsApi.md#postDepositRefund) | **POST** /transactions/deposit/{depositId}/refund | Devolver depósito |
| [**postDepositRefundWithHttpInfo**](DepositsApi.md#postDepositRefundWithHttpInfo) | **POST** /transactions/deposit/{depositId}/refund | Devolver depósito |



## getDeposit

> Deposit getDeposit(getDepositRequest)

Consultar depósito

Escopo: &#x60;DEPOSIT_READ&#x60;.  Pix recebido numa chave da conta sem cobrança. O &#x60;id&#x60; vem no webhook &#x60;DEPOSIT_RECEIVED&#x60;.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.DepositsApi;
import br.com.payzu.hub.api.DepositsApi.*;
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

        DepositsApi apiInstance = new DepositsApi(defaultClient);
        String depositId = "cmu4a1b2c000001s6xyz98765"; // String | Identificador do depósito.
        try {
            APIGetDepositRequest request = APIGetDepositRequest.newBuilder()
                .depositId(depositId)
                .build();
            Deposit result = apiInstance.getDeposit(request);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling DepositsApi#getDeposit");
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
| getDepositRequest | [**APIGetDepositRequest**](DepositsApi.md#APIGetDepositRequest)|-|-|

### Return type

[**Deposit**](Deposit.md)


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Depósito. |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **404** | Não encontrado, ou de outra conta. |  -  |
| **500** | Erro interno do servidor. |  -  |

## getDepositWithHttpInfo

> ApiResponse<Deposit> getDepositWithHttpInfo(getDepositRequest)

Consultar depósito

Escopo: &#x60;DEPOSIT_READ&#x60;.  Pix recebido numa chave da conta sem cobrança. O &#x60;id&#x60; vem no webhook &#x60;DEPOSIT_RECEIVED&#x60;.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.ApiResponse;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.DepositsApi;
import br.com.payzu.hub.api.DepositsApi.*;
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

        DepositsApi apiInstance = new DepositsApi(defaultClient);
        String depositId = "cmu4a1b2c000001s6xyz98765"; // String | Identificador do depósito.
        try {
            APIGetDepositRequest request = APIGetDepositRequest.newBuilder()
                .depositId(depositId)
                .build();
            ApiResponse<Deposit> response = apiInstance.getDepositWithHttpInfo(request);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling DepositsApi#getDeposit");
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
| getDepositRequest | [**APIGetDepositRequest**](DepositsApi.md#APIGetDepositRequest)|-|-|

### Return type

ApiResponse<[**Deposit**](Deposit.md)>


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Depósito. |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **404** | Não encontrado, ou de outra conta. |  -  |
| **500** | Erro interno do servidor. |  -  |


<a id="APIGetDepositRequest"></a>
## APIGetDepositRequest
### Properties

|     Name      |    Type       | Description   |     Notes    |
| ------------- | ------------- | ------------- | -------------|
| **depositId** | **String** | Identificador do depósito. | |



## getDepositReceipt

> Receipt getDepositReceipt(getDepositReceiptRequest)

Comprovante do depósito

Escopo: &#x60;DEPOSIT_READ&#x60;.  PDF do comprovante, em base64.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.DepositsApi;
import br.com.payzu.hub.api.DepositsApi.*;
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

        DepositsApi apiInstance = new DepositsApi(defaultClient);
        String depositId = "cmu4a1b2c000001s6xyz98765"; // String | Identificador do depósito.
        try {
            APIGetDepositReceiptRequest request = APIGetDepositReceiptRequest.newBuilder()
                .depositId(depositId)
                .build();
            Receipt result = apiInstance.getDepositReceipt(request);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling DepositsApi#getDepositReceipt");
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
| getDepositReceiptRequest | [**APIGetDepositReceiptRequest**](DepositsApi.md#APIGetDepositReceiptRequest)|-|-|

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

## getDepositReceiptWithHttpInfo

> ApiResponse<Receipt> getDepositReceiptWithHttpInfo(getDepositReceiptRequest)

Comprovante do depósito

Escopo: &#x60;DEPOSIT_READ&#x60;.  PDF do comprovante, em base64.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.ApiResponse;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.DepositsApi;
import br.com.payzu.hub.api.DepositsApi.*;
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

        DepositsApi apiInstance = new DepositsApi(defaultClient);
        String depositId = "cmu4a1b2c000001s6xyz98765"; // String | Identificador do depósito.
        try {
            APIGetDepositReceiptRequest request = APIGetDepositReceiptRequest.newBuilder()
                .depositId(depositId)
                .build();
            ApiResponse<Receipt> response = apiInstance.getDepositReceiptWithHttpInfo(request);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling DepositsApi#getDepositReceipt");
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
| getDepositReceiptRequest | [**APIGetDepositReceiptRequest**](DepositsApi.md#APIGetDepositReceiptRequest)|-|-|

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


<a id="APIGetDepositReceiptRequest"></a>
## APIGetDepositReceiptRequest
### Properties

|     Name      |    Type       | Description   |     Notes    |
| ------------- | ------------- | ------------- | -------------|
| **depositId** | **String** | Identificador do depósito. | |



## getDeposits

> DepositList getDeposits(getDepositsRequest)

Listar depósitos

Escopo: &#x60;DEPOSIT_READ&#x60;.  Pix recebidos nas chaves da conta sem cobrança, do mais recente para o mais antigo pela data do recebimento, paginados por cursor. Cada item tem a forma da consulta do depósito.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.DepositsApi;
import br.com.payzu.hub.api.DepositsApi.*;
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

        DepositsApi apiInstance = new DepositsApi(defaultClient);
        Long limit = 56L; // Long | Itens por página, de 1 a 100.
        String cursor = "cursor_example"; // String | `nextCursor` da página anterior.
        String endToEndId = "endToEndId_example"; // String | Identificador end-to-end do Pix, exato.
        String dateFrom = "dateFrom_example"; // String | Início do período, sobre a data do recebimento. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília.
        String dateTo = "dateTo_example"; // String | Fim do período, sobre a data do recebimento. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília.
        String sortDirection = "asc"; // String | O sentido da ordem pela data da lista: `desc` (padrão) do mais recente para o mais antigo, `asc` do mais antigo para o mais recente. O desempate é pelo identificador, no mesmo sentido.
        try {
            APIGetDepositsRequest request = APIGetDepositsRequest.newBuilder()
                .limit(limit)
                .cursor(cursor)
                .endToEndId(endToEndId)
                .dateFrom(dateFrom)
                .dateTo(dateTo)
                .sortDirection(sortDirection)
                .build();
            DepositList result = apiInstance.getDeposits(request);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling DepositsApi#getDeposits");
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
| getDepositsRequest | [**APIGetDepositsRequest**](DepositsApi.md#APIGetDepositsRequest)|-|-|

### Return type

[**DepositList**](DepositList.md)


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Página de depósitos. |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **500** | Erro interno do servidor. |  -  |

## getDepositsWithHttpInfo

> ApiResponse<DepositList> getDepositsWithHttpInfo(getDepositsRequest)

Listar depósitos

Escopo: &#x60;DEPOSIT_READ&#x60;.  Pix recebidos nas chaves da conta sem cobrança, do mais recente para o mais antigo pela data do recebimento, paginados por cursor. Cada item tem a forma da consulta do depósito.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.ApiResponse;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.DepositsApi;
import br.com.payzu.hub.api.DepositsApi.*;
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

        DepositsApi apiInstance = new DepositsApi(defaultClient);
        Long limit = 56L; // Long | Itens por página, de 1 a 100.
        String cursor = "cursor_example"; // String | `nextCursor` da página anterior.
        String endToEndId = "endToEndId_example"; // String | Identificador end-to-end do Pix, exato.
        String dateFrom = "dateFrom_example"; // String | Início do período, sobre a data do recebimento. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília.
        String dateTo = "dateTo_example"; // String | Fim do período, sobre a data do recebimento. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília.
        String sortDirection = "asc"; // String | O sentido da ordem pela data da lista: `desc` (padrão) do mais recente para o mais antigo, `asc` do mais antigo para o mais recente. O desempate é pelo identificador, no mesmo sentido.
        try {
            APIGetDepositsRequest request = APIGetDepositsRequest.newBuilder()
                .limit(limit)
                .cursor(cursor)
                .endToEndId(endToEndId)
                .dateFrom(dateFrom)
                .dateTo(dateTo)
                .sortDirection(sortDirection)
                .build();
            ApiResponse<DepositList> response = apiInstance.getDepositsWithHttpInfo(request);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling DepositsApi#getDeposits");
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
| getDepositsRequest | [**APIGetDepositsRequest**](DepositsApi.md#APIGetDepositsRequest)|-|-|

### Return type

ApiResponse<[**DepositList**](DepositList.md)>


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Página de depósitos. |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **500** | Erro interno do servidor. |  -  |


<a id="APIGetDepositsRequest"></a>
## APIGetDepositsRequest
### Properties

|     Name      |    Type       | Description   |     Notes    |
| ------------- | ------------- | ------------- | -------------|
| **limit** | **Long** | Itens por página, de 1 a 100. | [optional] |
| **cursor** | **String** | &#x60;nextCursor&#x60; da página anterior. | [optional] |
| **endToEndId** | **String** | Identificador end-to-end do Pix, exato. | [optional] |
| **dateFrom** | **String** | Início do período, sobre a data do recebimento. ISO 8601 ou &#x60;AAAA-MM-DD&#x60;; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. | [optional] |
| **dateTo** | **String** | Fim do período, sobre a data do recebimento. ISO 8601 ou &#x60;AAAA-MM-DD&#x60;; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. | [optional] |
| **sortDirection** | **String** | O sentido da ordem pela data da lista: &#x60;desc&#x60; (padrão) do mais recente para o mais antigo, &#x60;asc&#x60; do mais antigo para o mais recente. O desempate é pelo identificador, no mesmo sentido. | [optional] [enum: asc, desc] |



## postDepositRefund

> DepositRefunded postDepositRefund(postDepositRefundRequest)

Devolver depósito

Escopo: &#x60;REFUND&#x60;.  Devolve ao pagador um Pix recebido sem cobrança. A TED recebida não aceita devolução: o pedido responde &#x60;422&#x60; &#x60;REFUND_TED_NOT_SUPPORTED&#x60;, ou &#x60;DEPOSIT_BLOCKED&#x60; se o depósito estiver retido. Liberar o depósito e pedir de novo vale só para o Pix: a TED liberada segue recusada com &#x60;REFUND_TED_NOT_SUPPORTED&#x60;. Sem corpo ou sem &#x60;amount&#x60;, devolve o que resta. Corpo que não é JSON válido responde &#x60;400&#x60; &#x60;SCHEMA_MALFORMED_BODY&#x60;, e campo diferente de &#x60;amount&#x60; responde &#x60;400&#x60; &#x60;SCHEMA_INVALID&#x60;. A tarifa de estorno é somada por cima. Uma devolução de cada vez, e nenhuma enquanto o depósito estiver retido; o desfecho chega pelos webhooks &#x60;REFUND_COMPLETED&#x60; ou &#x60;REFUND_FAILED&#x60;, com &#x60;depositId&#x60;. Com &#x60;Idempotency-Key&#x60;, repetir o pedido depois de um &#x60;502&#x60; ou de um tempo esgotado devolve a mesma tentativa, sem uma segunda devolução.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.DepositsApi;
import br.com.payzu.hub.api.DepositsApi.*;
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

        DepositsApi apiInstance = new DepositsApi(defaultClient);
        String depositId = "cmu4a1b2c000001s6xyz98765"; // String | Identificador do depósito.
        String idempotencyKey = "5f0c1d2e-8a7b-4c3d-9e1f-2a3b4c5d6e7f"; // String | Valor único por pedido de devolução, de 1 a 255 caracteres ASCII visíveis, sem espaço. Repetir a chave com o mesmo pedido (o mesmo depósito e o mesmo `amount`, ou de novo sem `amount`) devolve a tentativa original no estado em que está, sem novo envio ao banco; com outro pedido, `409`. Vale por conta, sem expiração. Sem a chave, o pedido ainda é aceito, e a resposta traz `Deprecation` e `Sunset`; a partir de 1º de fevereiro de 2027, sem ela a resposta é `400 REFUND_MISSING_IDEMPOTENCY_KEY`. Se a operação da chave foi recusada, a repetição responde `409 REFUND_ALREADY_REFUSED`, e tentar de novo pede outra chave.
        CreateRefund createRefund = new CreateRefund(); // CreateRefund | 
        try {
            APIPostDepositRefundRequest request = APIPostDepositRefundRequest.newBuilder()
                .depositId(depositId)
                .idempotencyKey(idempotencyKey)
                .createRefund(createRefund)
                .build();
            DepositRefunded result = apiInstance.postDepositRefund(request);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling DepositsApi#postDepositRefund");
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
| postDepositRefundRequest | [**APIPostDepositRefundRequest**](DepositsApi.md#APIPostDepositRefundRequest)|-|-|

### Return type

[**DepositRefunded**](DepositRefunded.md)


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | O depósito relido, com a tentativa deste pedido em &#x60;refund&#x60; e em &#x60;refunds&#x60;. |  * Idempotent-Replayed - &#x60;true&#x60; quando a resposta é a repetição de uma operação que a mesma &#x60;Idempotency-Key&#x60; já tinha criado; o status não muda. Ausente quando a operação nasceu agora. <br>  * Deprecation - Só quando o pedido veio sem &#x60;Idempotency-Key&#x60; (RFC 9745): pedir sem a chave está descontinuado. Valor fixo, &#x60;@1796094000&#x60;. <br>  * Sunset - Só quando o pedido veio sem &#x60;Idempotency-Key&#x60; (RFC 8594): a partir desta data, o pedido sem a chave é &#x60;400&#x60;. Valor fixo, &#x60;Mon, 01 Feb 2027 03:00:00 GMT&#x60;. <br>  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **404** | Não encontrado, ou de outra conta. |  -  |
| **409** | Conflito com o estado atual. |  -  |
| **412** | Falta um passo antes desta operação. |  -  |
| **413** | Corpo da requisição acima de 1 MiB. |  -  |
| **422** | Recusa de regra de negócio. |  -  |
| **429** | Cota de requisições excedida. |  * Retry-After - Segundos até poder repetir. <br>  |
| **500** | Erro interno do servidor. |  -  |
| **502** | O banco parceiro não respondeu ou recusou. |  -  |
| **503** | Serviço de consulta ou limitador indisponível; nada foi feito. |  -  |

## postDepositRefundWithHttpInfo

> ApiResponse<DepositRefunded> postDepositRefundWithHttpInfo(postDepositRefundRequest)

Devolver depósito

Escopo: &#x60;REFUND&#x60;.  Devolve ao pagador um Pix recebido sem cobrança. A TED recebida não aceita devolução: o pedido responde &#x60;422&#x60; &#x60;REFUND_TED_NOT_SUPPORTED&#x60;, ou &#x60;DEPOSIT_BLOCKED&#x60; se o depósito estiver retido. Liberar o depósito e pedir de novo vale só para o Pix: a TED liberada segue recusada com &#x60;REFUND_TED_NOT_SUPPORTED&#x60;. Sem corpo ou sem &#x60;amount&#x60;, devolve o que resta. Corpo que não é JSON válido responde &#x60;400&#x60; &#x60;SCHEMA_MALFORMED_BODY&#x60;, e campo diferente de &#x60;amount&#x60; responde &#x60;400&#x60; &#x60;SCHEMA_INVALID&#x60;. A tarifa de estorno é somada por cima. Uma devolução de cada vez, e nenhuma enquanto o depósito estiver retido; o desfecho chega pelos webhooks &#x60;REFUND_COMPLETED&#x60; ou &#x60;REFUND_FAILED&#x60;, com &#x60;depositId&#x60;. Com &#x60;Idempotency-Key&#x60;, repetir o pedido depois de um &#x60;502&#x60; ou de um tempo esgotado devolve a mesma tentativa, sem uma segunda devolução.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.ApiResponse;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.DepositsApi;
import br.com.payzu.hub.api.DepositsApi.*;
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

        DepositsApi apiInstance = new DepositsApi(defaultClient);
        String depositId = "cmu4a1b2c000001s6xyz98765"; // String | Identificador do depósito.
        String idempotencyKey = "5f0c1d2e-8a7b-4c3d-9e1f-2a3b4c5d6e7f"; // String | Valor único por pedido de devolução, de 1 a 255 caracteres ASCII visíveis, sem espaço. Repetir a chave com o mesmo pedido (o mesmo depósito e o mesmo `amount`, ou de novo sem `amount`) devolve a tentativa original no estado em que está, sem novo envio ao banco; com outro pedido, `409`. Vale por conta, sem expiração. Sem a chave, o pedido ainda é aceito, e a resposta traz `Deprecation` e `Sunset`; a partir de 1º de fevereiro de 2027, sem ela a resposta é `400 REFUND_MISSING_IDEMPOTENCY_KEY`. Se a operação da chave foi recusada, a repetição responde `409 REFUND_ALREADY_REFUSED`, e tentar de novo pede outra chave.
        CreateRefund createRefund = new CreateRefund(); // CreateRefund | 
        try {
            APIPostDepositRefundRequest request = APIPostDepositRefundRequest.newBuilder()
                .depositId(depositId)
                .idempotencyKey(idempotencyKey)
                .createRefund(createRefund)
                .build();
            ApiResponse<DepositRefunded> response = apiInstance.postDepositRefundWithHttpInfo(request);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling DepositsApi#postDepositRefund");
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
| postDepositRefundRequest | [**APIPostDepositRefundRequest**](DepositsApi.md#APIPostDepositRefundRequest)|-|-|

### Return type

ApiResponse<[**DepositRefunded**](DepositRefunded.md)>


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | O depósito relido, com a tentativa deste pedido em &#x60;refund&#x60; e em &#x60;refunds&#x60;. |  * Idempotent-Replayed - &#x60;true&#x60; quando a resposta é a repetição de uma operação que a mesma &#x60;Idempotency-Key&#x60; já tinha criado; o status não muda. Ausente quando a operação nasceu agora. <br>  * Deprecation - Só quando o pedido veio sem &#x60;Idempotency-Key&#x60; (RFC 9745): pedir sem a chave está descontinuado. Valor fixo, &#x60;@1796094000&#x60;. <br>  * Sunset - Só quando o pedido veio sem &#x60;Idempotency-Key&#x60; (RFC 8594): a partir desta data, o pedido sem a chave é &#x60;400&#x60;. Valor fixo, &#x60;Mon, 01 Feb 2027 03:00:00 GMT&#x60;. <br>  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **404** | Não encontrado, ou de outra conta. |  -  |
| **409** | Conflito com o estado atual. |  -  |
| **412** | Falta um passo antes desta operação. |  -  |
| **413** | Corpo da requisição acima de 1 MiB. |  -  |
| **422** | Recusa de regra de negócio. |  -  |
| **429** | Cota de requisições excedida. |  * Retry-After - Segundos até poder repetir. <br>  |
| **500** | Erro interno do servidor. |  -  |
| **502** | O banco parceiro não respondeu ou recusou. |  -  |
| **503** | Serviço de consulta ou limitador indisponível; nada foi feito. |  -  |


<a id="APIPostDepositRefundRequest"></a>
## APIPostDepositRefundRequest
### Properties

|     Name      |    Type       | Description   |     Notes    |
| ------------- | ------------- | ------------- | -------------|
| **depositId** | **String** | Identificador do depósito. | |
| **idempotencyKey** | **String** | Valor único por pedido de devolução, de 1 a 255 caracteres ASCII visíveis, sem espaço. Repetir a chave com o mesmo pedido (o mesmo depósito e o mesmo &#x60;amount&#x60;, ou de novo sem &#x60;amount&#x60;) devolve a tentativa original no estado em que está, sem novo envio ao banco; com outro pedido, &#x60;409&#x60;. Vale por conta, sem expiração. Sem a chave, o pedido ainda é aceito, e a resposta traz &#x60;Deprecation&#x60; e &#x60;Sunset&#x60;; a partir de 1º de fevereiro de 2027, sem ela a resposta é &#x60;400 REFUND_MISSING_IDEMPOTENCY_KEY&#x60;. Se a operação da chave foi recusada, a repetição responde &#x60;409 REFUND_ALREADY_REFUSED&#x60;, e tentar de novo pede outra chave. | [optional] |
| **createRefund** | [**CreateRefund**](CreateRefund.md) |  | [optional] |


