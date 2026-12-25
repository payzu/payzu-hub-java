# ChargesApi

All URIs are relative to *https://api.hub.payzu.com.br/api/v1*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**getPayment**](ChargesApi.md#getPayment) | **GET** /transactions/payment/{paymentId} | Consultar cobrança |
| [**getPaymentWithHttpInfo**](ChargesApi.md#getPaymentWithHttpInfo) | **GET** /transactions/payment/{paymentId} | Consultar cobrança |
| [**getPaymentReceipt**](ChargesApi.md#getPaymentReceipt) | **GET** /transactions/payment/{paymentId}/receipt | Comprovante da cobrança |
| [**getPaymentReceiptWithHttpInfo**](ChargesApi.md#getPaymentReceiptWithHttpInfo) | **GET** /transactions/payment/{paymentId}/receipt | Comprovante da cobrança |
| [**getPayments**](ChargesApi.md#getPayments) | **GET** /transactions/payment | Listar cobranças |
| [**getPaymentsWithHttpInfo**](ChargesApi.md#getPaymentsWithHttpInfo) | **GET** /transactions/payment | Listar cobranças |
| [**postPayment**](ChargesApi.md#postPayment) | **POST** /transactions/payment | Criar cobrança Pix |
| [**postPaymentWithHttpInfo**](ChargesApi.md#postPaymentWithHttpInfo) | **POST** /transactions/payment | Criar cobrança Pix |
| [**postPaymentCancel**](ChargesApi.md#postPaymentCancel) | **POST** /transactions/payment/{paymentId}/cancel | Cancelar uma cobrança pendente |
| [**postPaymentCancelWithHttpInfo**](ChargesApi.md#postPaymentCancelWithHttpInfo) | **POST** /transactions/payment/{paymentId}/cancel | Cancelar uma cobrança pendente |
| [**postPaymentRefund**](ChargesApi.md#postPaymentRefund) | **POST** /transactions/payment/{paymentId}/refund | Estornar cobrança |
| [**postPaymentRefundWithHttpInfo**](ChargesApi.md#postPaymentRefundWithHttpInfo) | **POST** /transactions/payment/{paymentId}/refund | Estornar cobrança |



## getPayment

> Payment getPayment(getPaymentRequest)

Consultar cobrança

Escopo: &#x60;PAYMENT_READ&#x60;.  Cobrança com o QR Code, o pagador e os estornos. Aceita o &#x60;id&#x60; da cobrança e o &#x60;paymentId&#x60; dos webhooks. Cobrança de outra conta responde o mesmo &#x60;404&#x60; de uma inexistente.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.ChargesApi;
import br.com.payzu.hub.api.ChargesApi.*;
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

        ChargesApi apiInstance = new ChargesApi(defaultClient);
        String paymentId = "P20261005113205K7Q2M9XB4TC127431"; // String | Identificador da cobrança.
        try {
            APIGetPaymentRequest request = APIGetPaymentRequest.newBuilder()
                .paymentId(paymentId)
                .build();
            Payment result = apiInstance.getPayment(request);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling ChargesApi#getPayment");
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
| getPaymentRequest | [**APIGetPaymentRequest**](ChargesApi.md#APIGetPaymentRequest)|-|-|

### Return type

[**Payment**](Payment.md)


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Cobrança. |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **404** | Não encontrado, ou de outra conta. |  -  |
| **500** | Erro interno do servidor. |  -  |

## getPaymentWithHttpInfo

> ApiResponse<Payment> getPaymentWithHttpInfo(getPaymentRequest)

Consultar cobrança

Escopo: &#x60;PAYMENT_READ&#x60;.  Cobrança com o QR Code, o pagador e os estornos. Aceita o &#x60;id&#x60; da cobrança e o &#x60;paymentId&#x60; dos webhooks. Cobrança de outra conta responde o mesmo &#x60;404&#x60; de uma inexistente.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.ApiResponse;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.ChargesApi;
import br.com.payzu.hub.api.ChargesApi.*;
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

        ChargesApi apiInstance = new ChargesApi(defaultClient);
        String paymentId = "P20261005113205K7Q2M9XB4TC127431"; // String | Identificador da cobrança.
        try {
            APIGetPaymentRequest request = APIGetPaymentRequest.newBuilder()
                .paymentId(paymentId)
                .build();
            ApiResponse<Payment> response = apiInstance.getPaymentWithHttpInfo(request);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling ChargesApi#getPayment");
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
| getPaymentRequest | [**APIGetPaymentRequest**](ChargesApi.md#APIGetPaymentRequest)|-|-|

### Return type

ApiResponse<[**Payment**](Payment.md)>


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Cobrança. |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **404** | Não encontrado, ou de outra conta. |  -  |
| **500** | Erro interno do servidor. |  -  |


<a id="APIGetPaymentRequest"></a>
## APIGetPaymentRequest
### Properties

|     Name      |    Type       | Description   |     Notes    |
| ------------- | ------------- | ------------- | -------------|
| **paymentId** | **String** | Identificador da cobrança. | |



## getPaymentReceipt

> Receipt getPaymentReceipt(getPaymentReceiptRequest)

Comprovante da cobrança

Escopo: &#x60;PAYMENT_READ&#x60;.  PDF do comprovante, em base64. Só para cobrança &#x60;PAID&#x60; ou &#x60;REFUNDED&#x60;.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.ChargesApi;
import br.com.payzu.hub.api.ChargesApi.*;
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

        ChargesApi apiInstance = new ChargesApi(defaultClient);
        String paymentId = "P20261005113205K7Q2M9XB4TC127431"; // String | Identificador da cobrança.
        try {
            APIGetPaymentReceiptRequest request = APIGetPaymentReceiptRequest.newBuilder()
                .paymentId(paymentId)
                .build();
            Receipt result = apiInstance.getPaymentReceipt(request);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling ChargesApi#getPaymentReceipt");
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
| getPaymentReceiptRequest | [**APIGetPaymentReceiptRequest**](ChargesApi.md#APIGetPaymentReceiptRequest)|-|-|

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

## getPaymentReceiptWithHttpInfo

> ApiResponse<Receipt> getPaymentReceiptWithHttpInfo(getPaymentReceiptRequest)

Comprovante da cobrança

Escopo: &#x60;PAYMENT_READ&#x60;.  PDF do comprovante, em base64. Só para cobrança &#x60;PAID&#x60; ou &#x60;REFUNDED&#x60;.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.ApiResponse;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.ChargesApi;
import br.com.payzu.hub.api.ChargesApi.*;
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

        ChargesApi apiInstance = new ChargesApi(defaultClient);
        String paymentId = "P20261005113205K7Q2M9XB4TC127431"; // String | Identificador da cobrança.
        try {
            APIGetPaymentReceiptRequest request = APIGetPaymentReceiptRequest.newBuilder()
                .paymentId(paymentId)
                .build();
            ApiResponse<Receipt> response = apiInstance.getPaymentReceiptWithHttpInfo(request);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling ChargesApi#getPaymentReceipt");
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
| getPaymentReceiptRequest | [**APIGetPaymentReceiptRequest**](ChargesApi.md#APIGetPaymentReceiptRequest)|-|-|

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


<a id="APIGetPaymentReceiptRequest"></a>
## APIGetPaymentReceiptRequest
### Properties

|     Name      |    Type       | Description   |     Notes    |
| ------------- | ------------- | ------------- | -------------|
| **paymentId** | **String** | Identificador da cobrança. | |



## getPayments

> PaymentList getPayments(getPaymentsRequest)

Listar cobranças

Escopo: &#x60;PAYMENT_READ&#x60;.  Cobranças da conta, da mais recente para a mais antiga, paginadas por cursor. &#x60;payerName&#x60; e &#x60;payerDocument&#x60; são o cliente informado na criação.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.ChargesApi;
import br.com.payzu.hub.api.ChargesApi.*;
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

        ChargesApi apiInstance = new ChargesApi(defaultClient);
        Long limit = 56L; // Long | Itens por página, de 1 a 100.
        String cursor = "cursor_example"; // String | `nextCursor` da página anterior.
        String method = "PIX"; // String | Meio de pagamento.
        String status = "PENDING"; // String | Estado da cobrança.
        String dateFrom = "dateFrom_example"; // String | Início do período, sobre a data de criação. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília.
        String dateTo = "dateTo_example"; // String | Fim do período, sobre a data de criação. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília.
        String search = "search_example"; // String | Id, nome ou documento do cliente informado na criação. De 3 a 120 caracteres.
        String externalRef = "pedido-4821"; // String | Sua referência, exata.
        String endToEndId = "endToEndId_example"; // String | Identificador end-to-end do Pix, exato.
        String dateField = "createdAt"; // String | A data que o período (`dateFrom`/`dateTo`) e a ordem usam: `createdAt` (padrão), a criação da cobrança; ou `paidAt`, o pagamento. Com `paidAt` só vêm cobranças pagas, mesmo sem período: a que nunca foi paga não tem a data.
        String sortDirection = "asc"; // String | O sentido da ordem pela data da lista: `desc` (padrão) do mais recente para o mais antigo, `asc` do mais antigo para o mais recente. O desempate é pelo identificador, no mesmo sentido.
        try {
            APIGetPaymentsRequest request = APIGetPaymentsRequest.newBuilder()
                .limit(limit)
                .cursor(cursor)
                .method(method)
                .status(status)
                .dateFrom(dateFrom)
                .dateTo(dateTo)
                .search(search)
                .externalRef(externalRef)
                .endToEndId(endToEndId)
                .dateField(dateField)
                .sortDirection(sortDirection)
                .build();
            PaymentList result = apiInstance.getPayments(request);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling ChargesApi#getPayments");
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
| getPaymentsRequest | [**APIGetPaymentsRequest**](ChargesApi.md#APIGetPaymentsRequest)|-|-|

### Return type

[**PaymentList**](PaymentList.md)


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Página de cobranças. |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **500** | Erro interno do servidor. |  -  |

## getPaymentsWithHttpInfo

> ApiResponse<PaymentList> getPaymentsWithHttpInfo(getPaymentsRequest)

Listar cobranças

Escopo: &#x60;PAYMENT_READ&#x60;.  Cobranças da conta, da mais recente para a mais antiga, paginadas por cursor. &#x60;payerName&#x60; e &#x60;payerDocument&#x60; são o cliente informado na criação.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.ApiResponse;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.ChargesApi;
import br.com.payzu.hub.api.ChargesApi.*;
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

        ChargesApi apiInstance = new ChargesApi(defaultClient);
        Long limit = 56L; // Long | Itens por página, de 1 a 100.
        String cursor = "cursor_example"; // String | `nextCursor` da página anterior.
        String method = "PIX"; // String | Meio de pagamento.
        String status = "PENDING"; // String | Estado da cobrança.
        String dateFrom = "dateFrom_example"; // String | Início do período, sobre a data de criação. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília.
        String dateTo = "dateTo_example"; // String | Fim do período, sobre a data de criação. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília.
        String search = "search_example"; // String | Id, nome ou documento do cliente informado na criação. De 3 a 120 caracteres.
        String externalRef = "pedido-4821"; // String | Sua referência, exata.
        String endToEndId = "endToEndId_example"; // String | Identificador end-to-end do Pix, exato.
        String dateField = "createdAt"; // String | A data que o período (`dateFrom`/`dateTo`) e a ordem usam: `createdAt` (padrão), a criação da cobrança; ou `paidAt`, o pagamento. Com `paidAt` só vêm cobranças pagas, mesmo sem período: a que nunca foi paga não tem a data.
        String sortDirection = "asc"; // String | O sentido da ordem pela data da lista: `desc` (padrão) do mais recente para o mais antigo, `asc` do mais antigo para o mais recente. O desempate é pelo identificador, no mesmo sentido.
        try {
            APIGetPaymentsRequest request = APIGetPaymentsRequest.newBuilder()
                .limit(limit)
                .cursor(cursor)
                .method(method)
                .status(status)
                .dateFrom(dateFrom)
                .dateTo(dateTo)
                .search(search)
                .externalRef(externalRef)
                .endToEndId(endToEndId)
                .dateField(dateField)
                .sortDirection(sortDirection)
                .build();
            ApiResponse<PaymentList> response = apiInstance.getPaymentsWithHttpInfo(request);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling ChargesApi#getPayments");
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
| getPaymentsRequest | [**APIGetPaymentsRequest**](ChargesApi.md#APIGetPaymentsRequest)|-|-|

### Return type

ApiResponse<[**PaymentList**](PaymentList.md)>


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Página de cobranças. |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **500** | Erro interno do servidor. |  -  |


<a id="APIGetPaymentsRequest"></a>
## APIGetPaymentsRequest
### Properties

|     Name      |    Type       | Description   |     Notes    |
| ------------- | ------------- | ------------- | -------------|
| **limit** | **Long** | Itens por página, de 1 a 100. | [optional] |
| **cursor** | **String** | &#x60;nextCursor&#x60; da página anterior. | [optional] |
| **method** | **String** | Meio de pagamento. | [optional] [enum: PIX] |
| **status** | **String** | Estado da cobrança. | [optional] [enum: PENDING, PAID, REFUNDED, EXPIRED] |
| **dateFrom** | **String** | Início do período, sobre a data de criação. ISO 8601 ou &#x60;AAAA-MM-DD&#x60;; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. | [optional] |
| **dateTo** | **String** | Fim do período, sobre a data de criação. ISO 8601 ou &#x60;AAAA-MM-DD&#x60;; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. | [optional] |
| **search** | **String** | Id, nome ou documento do cliente informado na criação. De 3 a 120 caracteres. | [optional] |
| **externalRef** | **String** | Sua referência, exata. | [optional] |
| **endToEndId** | **String** | Identificador end-to-end do Pix, exato. | [optional] |
| **dateField** | **String** | A data que o período (&#x60;dateFrom&#x60;/&#x60;dateTo&#x60;) e a ordem usam: &#x60;createdAt&#x60; (padrão), a criação da cobrança; ou &#x60;paidAt&#x60;, o pagamento. Com &#x60;paidAt&#x60; só vêm cobranças pagas, mesmo sem período: a que nunca foi paga não tem a data. | [optional] [enum: createdAt, paidAt] |
| **sortDirection** | **String** | O sentido da ordem pela data da lista: &#x60;desc&#x60; (padrão) do mais recente para o mais antigo, &#x60;asc&#x60; do mais antigo para o mais recente. O desempate é pelo identificador, no mesmo sentido. | [optional] [enum: asc, desc] |



## postPayment

> Payment postPayment(postPaymentRequest)

Criar cobrança Pix

Escopo: &#x60;PAYMENT_WRITE&#x60;.  Cria uma cobrança e devolve o Pix copia e cola em &#x60;pix.qrCodeText&#x60;. A cobrança nasce &#x60;PENDING&#x60;; o saldo muda quando o pagamento é confirmado, e o aviso é o webhook &#x60;PAYMENT_PAID&#x60;. Cota: 60 por minuto por credencial e 120 por conta.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.ChargesApi;
import br.com.payzu.hub.api.ChargesApi.*;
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

        ChargesApi apiInstance = new ChargesApi(defaultClient);
        CreatePayment createPayment = new CreatePayment(); // CreatePayment | 
        String idempotencyKey = "7c1e9a04-5b2d-4f86-a3c1-0d9e8f7a6b5c"; // String | Opcional, de 1 a 255 caracteres ASCII visíveis, sem espaço. A mesma chave com o mesmo pedido devolve a cobrança que ela criou, com `200` e `Idempotent-Replayed: true`; com outro pedido, inclusive outro `externalRef`, a resposta é `409 PAYMENT_IDEMPOTENCY_KEY_REUSED`, com os campos diferentes em `details.fields`. `callbackUrl` fica fora da comparação. Convive com o `externalRef`: basta um dos dois. Vale por conta, sem expiração.
        try {
            APIPostPaymentRequest request = APIPostPaymentRequest.newBuilder()
                .createPayment(createPayment)
                .idempotencyKey(idempotencyKey)
                .build();
            Payment result = apiInstance.postPayment(request);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling ChargesApi#postPayment");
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
| postPaymentRequest | [**APIPostPaymentRequest**](ChargesApi.md#APIPostPaymentRequest)|-|-|

### Return type

[**Payment**](Payment.md)


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | O &#x60;externalRef&#x60; já tinha uma cobrança com os mesmos dados; ela é devolvida e nada é criado. |  * Idempotent-Replayed - &#x60;true&#x60; quando a resposta é a repetição de uma operação que a mesma &#x60;Idempotency-Key&#x60; já tinha criado; o status não muda. Ausente quando a operação nasceu agora. <br>  |
| **201** | Cobrança criada. |  * Idempotent-Replayed - &#x60;true&#x60; quando a resposta é a repetição de uma operação que a mesma &#x60;Idempotency-Key&#x60; já tinha criado; o status não muda. Ausente quando a operação nasceu agora. <br>  |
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

## postPaymentWithHttpInfo

> ApiResponse<Payment> postPaymentWithHttpInfo(postPaymentRequest)

Criar cobrança Pix

Escopo: &#x60;PAYMENT_WRITE&#x60;.  Cria uma cobrança e devolve o Pix copia e cola em &#x60;pix.qrCodeText&#x60;. A cobrança nasce &#x60;PENDING&#x60;; o saldo muda quando o pagamento é confirmado, e o aviso é o webhook &#x60;PAYMENT_PAID&#x60;. Cota: 60 por minuto por credencial e 120 por conta.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.ApiResponse;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.ChargesApi;
import br.com.payzu.hub.api.ChargesApi.*;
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

        ChargesApi apiInstance = new ChargesApi(defaultClient);
        CreatePayment createPayment = new CreatePayment(); // CreatePayment | 
        String idempotencyKey = "7c1e9a04-5b2d-4f86-a3c1-0d9e8f7a6b5c"; // String | Opcional, de 1 a 255 caracteres ASCII visíveis, sem espaço. A mesma chave com o mesmo pedido devolve a cobrança que ela criou, com `200` e `Idempotent-Replayed: true`; com outro pedido, inclusive outro `externalRef`, a resposta é `409 PAYMENT_IDEMPOTENCY_KEY_REUSED`, com os campos diferentes em `details.fields`. `callbackUrl` fica fora da comparação. Convive com o `externalRef`: basta um dos dois. Vale por conta, sem expiração.
        try {
            APIPostPaymentRequest request = APIPostPaymentRequest.newBuilder()
                .createPayment(createPayment)
                .idempotencyKey(idempotencyKey)
                .build();
            ApiResponse<Payment> response = apiInstance.postPaymentWithHttpInfo(request);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling ChargesApi#postPayment");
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
| postPaymentRequest | [**APIPostPaymentRequest**](ChargesApi.md#APIPostPaymentRequest)|-|-|

### Return type

ApiResponse<[**Payment**](Payment.md)>


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | O &#x60;externalRef&#x60; já tinha uma cobrança com os mesmos dados; ela é devolvida e nada é criado. |  * Idempotent-Replayed - &#x60;true&#x60; quando a resposta é a repetição de uma operação que a mesma &#x60;Idempotency-Key&#x60; já tinha criado; o status não muda. Ausente quando a operação nasceu agora. <br>  |
| **201** | Cobrança criada. |  * Idempotent-Replayed - &#x60;true&#x60; quando a resposta é a repetição de uma operação que a mesma &#x60;Idempotency-Key&#x60; já tinha criado; o status não muda. Ausente quando a operação nasceu agora. <br>  |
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


<a id="APIPostPaymentRequest"></a>
## APIPostPaymentRequest
### Properties

|     Name      |    Type       | Description   |     Notes    |
| ------------- | ------------- | ------------- | -------------|
| **createPayment** | [**CreatePayment**](CreatePayment.md) |  | |
| **idempotencyKey** | **String** | Opcional, de 1 a 255 caracteres ASCII visíveis, sem espaço. A mesma chave com o mesmo pedido devolve a cobrança que ela criou, com &#x60;200&#x60; e &#x60;Idempotent-Replayed: true&#x60;; com outro pedido, inclusive outro &#x60;externalRef&#x60;, a resposta é &#x60;409 PAYMENT_IDEMPOTENCY_KEY_REUSED&#x60;, com os campos diferentes em &#x60;details.fields&#x60;. &#x60;callbackUrl&#x60; fica fora da comparação. Convive com o &#x60;externalRef&#x60;: basta um dos dois. Vale por conta, sem expiração. | [optional] |



## postPaymentCancel

> Payment postPaymentCancel(postPaymentCancelRequest)

Cancelar uma cobrança pendente

Cancela uma cobrança Pix ainda pendente, encerrando o QR Code como &#x60;EXPIRED&#x60; com &#x60;canceledAt&#x60; preenchido.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.ChargesApi;
import br.com.payzu.hub.api.ChargesApi.*;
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

        ChargesApi apiInstance = new ChargesApi(defaultClient);
        String paymentId = "P20261005113205K7Q2M9XB4TC127431"; // String | Identificador da cobrança.
        try {
            APIPostPaymentCancelRequest request = APIPostPaymentCancelRequest.newBuilder()
                .paymentId(paymentId)
                .build();
            Payment result = apiInstance.postPaymentCancel(request);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling ChargesApi#postPaymentCancel");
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
| postPaymentCancelRequest | [**APIPostPaymentCancelRequest**](ChargesApi.md#APIPostPaymentCancelRequest)|-|-|

### Return type

[**Payment**](Payment.md)


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Cobrança cancelada |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **404** | Não encontrado, ou de outra conta. |  -  |
| **412** | Pré-requisito pendente |  -  |
| **422** | Cobrança não pode ser cancelada |  -  |
| **500** | Erro interno do servidor. |  -  |
| **502** | Falha na instituição financeira |  -  |

## postPaymentCancelWithHttpInfo

> ApiResponse<Payment> postPaymentCancelWithHttpInfo(postPaymentCancelRequest)

Cancelar uma cobrança pendente

Cancela uma cobrança Pix ainda pendente, encerrando o QR Code como &#x60;EXPIRED&#x60; com &#x60;canceledAt&#x60; preenchido.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.ApiResponse;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.ChargesApi;
import br.com.payzu.hub.api.ChargesApi.*;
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

        ChargesApi apiInstance = new ChargesApi(defaultClient);
        String paymentId = "P20261005113205K7Q2M9XB4TC127431"; // String | Identificador da cobrança.
        try {
            APIPostPaymentCancelRequest request = APIPostPaymentCancelRequest.newBuilder()
                .paymentId(paymentId)
                .build();
            ApiResponse<Payment> response = apiInstance.postPaymentCancelWithHttpInfo(request);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling ChargesApi#postPaymentCancel");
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
| postPaymentCancelRequest | [**APIPostPaymentCancelRequest**](ChargesApi.md#APIPostPaymentCancelRequest)|-|-|

### Return type

ApiResponse<[**Payment**](Payment.md)>


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Cobrança cancelada |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **404** | Não encontrado, ou de outra conta. |  -  |
| **412** | Pré-requisito pendente |  -  |
| **422** | Cobrança não pode ser cancelada |  -  |
| **500** | Erro interno do servidor. |  -  |
| **502** | Falha na instituição financeira |  -  |


<a id="APIPostPaymentCancelRequest"></a>
## APIPostPaymentCancelRequest
### Properties

|     Name      |    Type       | Description   |     Notes    |
| ------------- | ------------- | ------------- | -------------|
| **paymentId** | **String** | Identificador da cobrança. | |



## postPaymentRefund

> PaymentRefunded postPaymentRefund(postPaymentRefundRequest)

Estornar cobrança

Escopo: &#x60;REFUND&#x60;.  Devolve ao pagador. Sem corpo ou sem &#x60;amount&#x60;, devolve o que resta. Corpo que não é JSON válido responde &#x60;400&#x60; &#x60;SCHEMA_MALFORMED_BODY&#x60;, e campo diferente de &#x60;amount&#x60; responde &#x60;400&#x60; &#x60;SCHEMA_INVALID&#x60;. A tarifa de estorno é somada por cima. Um estorno de cada vez por cobrança; o desfecho chega pelos webhooks &#x60;REFUND_COMPLETED&#x60; ou &#x60;REFUND_FAILED&#x60;. Conta na cota do saque. Com &#x60;Idempotency-Key&#x60;, repetir o pedido depois de um &#x60;502&#x60; ou de um tempo esgotado devolve a mesma tentativa, sem uma segunda devolução.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.ChargesApi;
import br.com.payzu.hub.api.ChargesApi.*;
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

        ChargesApi apiInstance = new ChargesApi(defaultClient);
        String paymentId = "P20261005113205K7Q2M9XB4TC127431"; // String | Identificador da cobrança.
        String idempotencyKey = "5f0c1d2e-8a7b-4c3d-9e1f-2a3b4c5d6e7f"; // String | Valor único por pedido de devolução, de 1 a 255 caracteres ASCII visíveis, sem espaço. Repetir a chave com o mesmo pedido (a mesma cobrança e o mesmo `amount`, ou de novo sem `amount`) devolve a tentativa original no estado em que está, sem novo envio ao banco; com outro pedido, `409`. Vale por conta, sem expiração. Sem a chave, o pedido ainda é aceito, e a resposta traz `Deprecation` e `Sunset`; a partir de 1º de fevereiro de 2027, sem ela a resposta é `400 REFUND_MISSING_IDEMPOTENCY_KEY`. Se a operação da chave foi recusada, a repetição responde `409 REFUND_ALREADY_REFUSED`, e tentar de novo pede outra chave.
        CreateRefund createRefund = new CreateRefund(); // CreateRefund | 
        try {
            APIPostPaymentRefundRequest request = APIPostPaymentRefundRequest.newBuilder()
                .paymentId(paymentId)
                .idempotencyKey(idempotencyKey)
                .createRefund(createRefund)
                .build();
            PaymentRefunded result = apiInstance.postPaymentRefund(request);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling ChargesApi#postPaymentRefund");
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
| postPaymentRefundRequest | [**APIPostPaymentRefundRequest**](ChargesApi.md#APIPostPaymentRefundRequest)|-|-|

### Return type

[**PaymentRefunded**](PaymentRefunded.md)


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | A cobrança relida, com a tentativa deste pedido em &#x60;refund&#x60; e em &#x60;refunds&#x60;. |  * Idempotent-Replayed - &#x60;true&#x60; quando a resposta é a repetição de uma operação que a mesma &#x60;Idempotency-Key&#x60; já tinha criado; o status não muda. Ausente quando a operação nasceu agora. <br>  * Deprecation - Só quando o pedido veio sem &#x60;Idempotency-Key&#x60; (RFC 9745): pedir sem a chave está descontinuado. Valor fixo, &#x60;@1796094000&#x60;. <br>  * Sunset - Só quando o pedido veio sem &#x60;Idempotency-Key&#x60; (RFC 8594): a partir desta data, o pedido sem a chave é &#x60;400&#x60;. Valor fixo, &#x60;Mon, 01 Feb 2027 03:00:00 GMT&#x60;. <br>  |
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

## postPaymentRefundWithHttpInfo

> ApiResponse<PaymentRefunded> postPaymentRefundWithHttpInfo(postPaymentRefundRequest)

Estornar cobrança

Escopo: &#x60;REFUND&#x60;.  Devolve ao pagador. Sem corpo ou sem &#x60;amount&#x60;, devolve o que resta. Corpo que não é JSON válido responde &#x60;400&#x60; &#x60;SCHEMA_MALFORMED_BODY&#x60;, e campo diferente de &#x60;amount&#x60; responde &#x60;400&#x60; &#x60;SCHEMA_INVALID&#x60;. A tarifa de estorno é somada por cima. Um estorno de cada vez por cobrança; o desfecho chega pelos webhooks &#x60;REFUND_COMPLETED&#x60; ou &#x60;REFUND_FAILED&#x60;. Conta na cota do saque. Com &#x60;Idempotency-Key&#x60;, repetir o pedido depois de um &#x60;502&#x60; ou de um tempo esgotado devolve a mesma tentativa, sem uma segunda devolução.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.ApiResponse;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.ChargesApi;
import br.com.payzu.hub.api.ChargesApi.*;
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

        ChargesApi apiInstance = new ChargesApi(defaultClient);
        String paymentId = "P20261005113205K7Q2M9XB4TC127431"; // String | Identificador da cobrança.
        String idempotencyKey = "5f0c1d2e-8a7b-4c3d-9e1f-2a3b4c5d6e7f"; // String | Valor único por pedido de devolução, de 1 a 255 caracteres ASCII visíveis, sem espaço. Repetir a chave com o mesmo pedido (a mesma cobrança e o mesmo `amount`, ou de novo sem `amount`) devolve a tentativa original no estado em que está, sem novo envio ao banco; com outro pedido, `409`. Vale por conta, sem expiração. Sem a chave, o pedido ainda é aceito, e a resposta traz `Deprecation` e `Sunset`; a partir de 1º de fevereiro de 2027, sem ela a resposta é `400 REFUND_MISSING_IDEMPOTENCY_KEY`. Se a operação da chave foi recusada, a repetição responde `409 REFUND_ALREADY_REFUSED`, e tentar de novo pede outra chave.
        CreateRefund createRefund = new CreateRefund(); // CreateRefund | 
        try {
            APIPostPaymentRefundRequest request = APIPostPaymentRefundRequest.newBuilder()
                .paymentId(paymentId)
                .idempotencyKey(idempotencyKey)
                .createRefund(createRefund)
                .build();
            ApiResponse<PaymentRefunded> response = apiInstance.postPaymentRefundWithHttpInfo(request);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling ChargesApi#postPaymentRefund");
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
| postPaymentRefundRequest | [**APIPostPaymentRefundRequest**](ChargesApi.md#APIPostPaymentRefundRequest)|-|-|

### Return type

ApiResponse<[**PaymentRefunded**](PaymentRefunded.md)>


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | A cobrança relida, com a tentativa deste pedido em &#x60;refund&#x60; e em &#x60;refunds&#x60;. |  * Idempotent-Replayed - &#x60;true&#x60; quando a resposta é a repetição de uma operação que a mesma &#x60;Idempotency-Key&#x60; já tinha criado; o status não muda. Ausente quando a operação nasceu agora. <br>  * Deprecation - Só quando o pedido veio sem &#x60;Idempotency-Key&#x60; (RFC 9745): pedir sem a chave está descontinuado. Valor fixo, &#x60;@1796094000&#x60;. <br>  * Sunset - Só quando o pedido veio sem &#x60;Idempotency-Key&#x60; (RFC 8594): a partir desta data, o pedido sem a chave é &#x60;400&#x60;. Valor fixo, &#x60;Mon, 01 Feb 2027 03:00:00 GMT&#x60;. <br>  |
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


<a id="APIPostPaymentRefundRequest"></a>
## APIPostPaymentRefundRequest
### Properties

|     Name      |    Type       | Description   |     Notes    |
| ------------- | ------------- | ------------- | -------------|
| **paymentId** | **String** | Identificador da cobrança. | |
| **idempotencyKey** | **String** | Valor único por pedido de devolução, de 1 a 255 caracteres ASCII visíveis, sem espaço. Repetir a chave com o mesmo pedido (a mesma cobrança e o mesmo &#x60;amount&#x60;, ou de novo sem &#x60;amount&#x60;) devolve a tentativa original no estado em que está, sem novo envio ao banco; com outro pedido, &#x60;409&#x60;. Vale por conta, sem expiração. Sem a chave, o pedido ainda é aceito, e a resposta traz &#x60;Deprecation&#x60; e &#x60;Sunset&#x60;; a partir de 1º de fevereiro de 2027, sem ela a resposta é &#x60;400 REFUND_MISSING_IDEMPOTENCY_KEY&#x60;. Se a operação da chave foi recusada, a repetição responde &#x60;409 REFUND_ALREADY_REFUSED&#x60;, e tentar de novo pede outra chave. | [optional] |
| **createRefund** | [**CreateRefund**](CreateRefund.md) |  | [optional] |


