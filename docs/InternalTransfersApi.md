# InternalTransfersApi

All URIs are relative to *https://api.hub.payzu.com.br/api/v1*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**getInternalTransfer**](InternalTransfersApi.md#getInternalTransfer) | **GET** /transactions/internal-transfer/{transferId} | Consultar transferência |
| [**getInternalTransferWithHttpInfo**](InternalTransfersApi.md#getInternalTransferWithHttpInfo) | **GET** /transactions/internal-transfer/{transferId} | Consultar transferência |
| [**getInternalTransferReceipt**](InternalTransfersApi.md#getInternalTransferReceipt) | **GET** /transactions/internal-transfer/{transferId}/receipt | Comprovante da transferência |
| [**getInternalTransferReceiptWithHttpInfo**](InternalTransfersApi.md#getInternalTransferReceiptWithHttpInfo) | **GET** /transactions/internal-transfer/{transferId}/receipt | Comprovante da transferência |
| [**getInternalTransfers**](InternalTransfersApi.md#getInternalTransfers) | **GET** /transactions/internal-transfer | Listar transferências |
| [**getInternalTransfersWithHttpInfo**](InternalTransfersApi.md#getInternalTransfersWithHttpInfo) | **GET** /transactions/internal-transfer | Listar transferências |
| [**postInternalTransfer**](InternalTransfersApi.md#postInternalTransfer) | **POST** /transactions/internal-transfer | Transferir para outra conta PayZu |
| [**postInternalTransferWithHttpInfo**](InternalTransfersApi.md#postInternalTransferWithHttpInfo) | **POST** /transactions/internal-transfer | Transferir para outra conta PayZu |



## getInternalTransfer

> InternalTransfer getInternalTransfer(getInternalTransferRequest)

Consultar transferência

Escopo: &#x60;INTERNAL_TRANSFER_READ&#x60;.  Transferência enviada ou recebida. Aceita o &#x60;id&#x60; da transferência e o &#x60;transferId&#x60; dos webhooks. A recebida que não está &#x60;CONFIRMED&#x60; responde &#x60;404&#x60;.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.InternalTransfersApi;
import br.com.payzu.hub.api.InternalTransfersApi.*;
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

        InternalTransfersApi apiInstance = new InternalTransfersApi(defaultClient);
        String transferId = "P20261005120244L9G3VH6KMAC127431"; // String | Identificador da transferência.
        try {
            APIGetInternalTransferRequest request = APIGetInternalTransferRequest.newBuilder()
                .transferId(transferId)
                .build();
            InternalTransfer result = apiInstance.getInternalTransfer(request);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling InternalTransfersApi#getInternalTransfer");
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
| getInternalTransferRequest | [**APIGetInternalTransferRequest**](InternalTransfersApi.md#APIGetInternalTransferRequest)|-|-|

### Return type

[**InternalTransfer**](InternalTransfer.md)


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Transferência. |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **404** | Não encontrado, ou de outra conta. |  -  |
| **500** | Erro interno do servidor. |  -  |

## getInternalTransferWithHttpInfo

> ApiResponse<InternalTransfer> getInternalTransferWithHttpInfo(getInternalTransferRequest)

Consultar transferência

Escopo: &#x60;INTERNAL_TRANSFER_READ&#x60;.  Transferência enviada ou recebida. Aceita o &#x60;id&#x60; da transferência e o &#x60;transferId&#x60; dos webhooks. A recebida que não está &#x60;CONFIRMED&#x60; responde &#x60;404&#x60;.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.ApiResponse;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.InternalTransfersApi;
import br.com.payzu.hub.api.InternalTransfersApi.*;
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

        InternalTransfersApi apiInstance = new InternalTransfersApi(defaultClient);
        String transferId = "P20261005120244L9G3VH6KMAC127431"; // String | Identificador da transferência.
        try {
            APIGetInternalTransferRequest request = APIGetInternalTransferRequest.newBuilder()
                .transferId(transferId)
                .build();
            ApiResponse<InternalTransfer> response = apiInstance.getInternalTransferWithHttpInfo(request);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling InternalTransfersApi#getInternalTransfer");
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
| getInternalTransferRequest | [**APIGetInternalTransferRequest**](InternalTransfersApi.md#APIGetInternalTransferRequest)|-|-|

### Return type

ApiResponse<[**InternalTransfer**](InternalTransfer.md)>


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Transferência. |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **404** | Não encontrado, ou de outra conta. |  -  |
| **500** | Erro interno do servidor. |  -  |


<a id="APIGetInternalTransferRequest"></a>
## APIGetInternalTransferRequest
### Properties

|     Name      |    Type       | Description   |     Notes    |
| ------------- | ------------- | ------------- | -------------|
| **transferId** | **String** | Identificador da transferência. | |



## getInternalTransferReceipt

> Receipt getInternalTransferReceipt(getInternalTransferReceiptRequest)

Comprovante da transferência

Escopo: &#x60;INTERNAL_TRANSFER_READ&#x60;.  PDF do comprovante, em base64. Só para transferência &#x60;CONFIRMED&#x60;. Não é comprovante de Pix e não tem end-to-end. Para quem recebeu, a que não está &#x60;CONFIRMED&#x60; responde &#x60;404&#x60;.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.InternalTransfersApi;
import br.com.payzu.hub.api.InternalTransfersApi.*;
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

        InternalTransfersApi apiInstance = new InternalTransfersApi(defaultClient);
        String transferId = "P20261005120244L9G3VH6KMAC127431"; // String | Identificador da transferência.
        try {
            APIGetInternalTransferReceiptRequest request = APIGetInternalTransferReceiptRequest.newBuilder()
                .transferId(transferId)
                .build();
            Receipt result = apiInstance.getInternalTransferReceipt(request);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling InternalTransfersApi#getInternalTransferReceipt");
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
| getInternalTransferReceiptRequest | [**APIGetInternalTransferReceiptRequest**](InternalTransfersApi.md#APIGetInternalTransferReceiptRequest)|-|-|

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

## getInternalTransferReceiptWithHttpInfo

> ApiResponse<Receipt> getInternalTransferReceiptWithHttpInfo(getInternalTransferReceiptRequest)

Comprovante da transferência

Escopo: &#x60;INTERNAL_TRANSFER_READ&#x60;.  PDF do comprovante, em base64. Só para transferência &#x60;CONFIRMED&#x60;. Não é comprovante de Pix e não tem end-to-end. Para quem recebeu, a que não está &#x60;CONFIRMED&#x60; responde &#x60;404&#x60;.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.ApiResponse;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.InternalTransfersApi;
import br.com.payzu.hub.api.InternalTransfersApi.*;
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

        InternalTransfersApi apiInstance = new InternalTransfersApi(defaultClient);
        String transferId = "P20261005120244L9G3VH6KMAC127431"; // String | Identificador da transferência.
        try {
            APIGetInternalTransferReceiptRequest request = APIGetInternalTransferReceiptRequest.newBuilder()
                .transferId(transferId)
                .build();
            ApiResponse<Receipt> response = apiInstance.getInternalTransferReceiptWithHttpInfo(request);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling InternalTransfersApi#getInternalTransferReceipt");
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
| getInternalTransferReceiptRequest | [**APIGetInternalTransferReceiptRequest**](InternalTransfersApi.md#APIGetInternalTransferReceiptRequest)|-|-|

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


<a id="APIGetInternalTransferReceiptRequest"></a>
## APIGetInternalTransferReceiptRequest
### Properties

|     Name      |    Type       | Description   |     Notes    |
| ------------- | ------------- | ------------- | -------------|
| **transferId** | **String** | Identificador da transferência. | |



## getInternalTransfers

> InternalTransferList getInternalTransfers(getInternalTransfersRequest)

Listar transferências

Escopo: &#x60;INTERNAL_TRANSFER_READ&#x60;.  Transferências enviadas e recebidas pela conta, da mais recente para a mais antiga, paginadas por cursor. As recebidas só aparecem quando &#x60;CONFIRMED&#x60;, com qualquer filtro.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.InternalTransfersApi;
import br.com.payzu.hub.api.InternalTransfersApi.*;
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

        InternalTransfersApi apiInstance = new InternalTransfersApi(defaultClient);
        Long limit = 56L; // Long | Itens por página, de 1 a 100.
        String cursor = "cursor_example"; // String | `nextCursor` da página anterior.
        String status = "AWAITING_APPROVAL"; // String | Estado da transferência.
        String side = "SENT"; // String | Só um lado: `SENT` ou `RECEIVED`. Sem ele, vêm os dois.
        String dateFrom = "dateFrom_example"; // String | Início do período, sobre a data de criação. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília.
        String dateTo = "dateTo_example"; // String | Fim do período, sobre a data de criação. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília.
        String endToEndId = "endToEndId_example"; // String | Identificador end-to-end do Pix, exato.
        String sortDirection = "asc"; // String | O sentido da ordem pela data da lista: `desc` (padrão) do mais recente para o mais antigo, `asc` do mais antigo para o mais recente. O desempate é pelo identificador, no mesmo sentido.
        String dateField = "createdAt"; // String | A data que o período (`dateFrom`/`dateTo`) e a ordem usam: `createdAt` (padrão), o pedido; ou `confirmedAt`, a confirmação. Com `confirmedAt` só vêm transferências confirmadas, mesmo sem período: a que não confirmou não tem a data.
        try {
            APIGetInternalTransfersRequest request = APIGetInternalTransfersRequest.newBuilder()
                .limit(limit)
                .cursor(cursor)
                .status(status)
                .side(side)
                .dateFrom(dateFrom)
                .dateTo(dateTo)
                .endToEndId(endToEndId)
                .sortDirection(sortDirection)
                .dateField(dateField)
                .build();
            InternalTransferList result = apiInstance.getInternalTransfers(request);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling InternalTransfersApi#getInternalTransfers");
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
| getInternalTransfersRequest | [**APIGetInternalTransfersRequest**](InternalTransfersApi.md#APIGetInternalTransfersRequest)|-|-|

### Return type

[**InternalTransferList**](InternalTransferList.md)


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Página de transferências. |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **500** | Erro interno do servidor. |  -  |

## getInternalTransfersWithHttpInfo

> ApiResponse<InternalTransferList> getInternalTransfersWithHttpInfo(getInternalTransfersRequest)

Listar transferências

Escopo: &#x60;INTERNAL_TRANSFER_READ&#x60;.  Transferências enviadas e recebidas pela conta, da mais recente para a mais antiga, paginadas por cursor. As recebidas só aparecem quando &#x60;CONFIRMED&#x60;, com qualquer filtro.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.ApiResponse;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.InternalTransfersApi;
import br.com.payzu.hub.api.InternalTransfersApi.*;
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

        InternalTransfersApi apiInstance = new InternalTransfersApi(defaultClient);
        Long limit = 56L; // Long | Itens por página, de 1 a 100.
        String cursor = "cursor_example"; // String | `nextCursor` da página anterior.
        String status = "AWAITING_APPROVAL"; // String | Estado da transferência.
        String side = "SENT"; // String | Só um lado: `SENT` ou `RECEIVED`. Sem ele, vêm os dois.
        String dateFrom = "dateFrom_example"; // String | Início do período, sobre a data de criação. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília.
        String dateTo = "dateTo_example"; // String | Fim do período, sobre a data de criação. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília.
        String endToEndId = "endToEndId_example"; // String | Identificador end-to-end do Pix, exato.
        String sortDirection = "asc"; // String | O sentido da ordem pela data da lista: `desc` (padrão) do mais recente para o mais antigo, `asc` do mais antigo para o mais recente. O desempate é pelo identificador, no mesmo sentido.
        String dateField = "createdAt"; // String | A data que o período (`dateFrom`/`dateTo`) e a ordem usam: `createdAt` (padrão), o pedido; ou `confirmedAt`, a confirmação. Com `confirmedAt` só vêm transferências confirmadas, mesmo sem período: a que não confirmou não tem a data.
        try {
            APIGetInternalTransfersRequest request = APIGetInternalTransfersRequest.newBuilder()
                .limit(limit)
                .cursor(cursor)
                .status(status)
                .side(side)
                .dateFrom(dateFrom)
                .dateTo(dateTo)
                .endToEndId(endToEndId)
                .sortDirection(sortDirection)
                .dateField(dateField)
                .build();
            ApiResponse<InternalTransferList> response = apiInstance.getInternalTransfersWithHttpInfo(request);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling InternalTransfersApi#getInternalTransfers");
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
| getInternalTransfersRequest | [**APIGetInternalTransfersRequest**](InternalTransfersApi.md#APIGetInternalTransfersRequest)|-|-|

### Return type

ApiResponse<[**InternalTransferList**](InternalTransferList.md)>


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Página de transferências. |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **500** | Erro interno do servidor. |  -  |


<a id="APIGetInternalTransfersRequest"></a>
## APIGetInternalTransfersRequest
### Properties

|     Name      |    Type       | Description   |     Notes    |
| ------------- | ------------- | ------------- | -------------|
| **limit** | **Long** | Itens por página, de 1 a 100. | [optional] |
| **cursor** | **String** | &#x60;nextCursor&#x60; da página anterior. | [optional] |
| **status** | **String** | Estado da transferência. | [optional] [enum: AWAITING_APPROVAL, REQUESTED, CONFIRMED, FAILED, CANCELLED] |
| **side** | **String** | Só um lado: &#x60;SENT&#x60; ou &#x60;RECEIVED&#x60;. Sem ele, vêm os dois. | [optional] [enum: SENT, RECEIVED] |
| **dateFrom** | **String** | Início do período, sobre a data de criação. ISO 8601 ou &#x60;AAAA-MM-DD&#x60;; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. | [optional] |
| **dateTo** | **String** | Fim do período, sobre a data de criação. ISO 8601 ou &#x60;AAAA-MM-DD&#x60;; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. | [optional] |
| **endToEndId** | **String** | Identificador end-to-end do Pix, exato. | [optional] |
| **sortDirection** | **String** | O sentido da ordem pela data da lista: &#x60;desc&#x60; (padrão) do mais recente para o mais antigo, &#x60;asc&#x60; do mais antigo para o mais recente. O desempate é pelo identificador, no mesmo sentido. | [optional] [enum: asc, desc] |
| **dateField** | **String** | A data que o período (&#x60;dateFrom&#x60;/&#x60;dateTo&#x60;) e a ordem usam: &#x60;createdAt&#x60; (padrão), o pedido; ou &#x60;confirmedAt&#x60;, a confirmação. Com &#x60;confirmedAt&#x60; só vêm transferências confirmadas, mesmo sem período: a que não confirmou não tem a data. | [optional] [enum: createdAt, confirmedAt] |



## postInternalTransfer

> InternalTransfer postInternalTransfer(postInternalTransferRequest)

Transferir para outra conta PayZu

Escopo: &#x60;INTERNAL_TRANSFER&#x60;.  Move saldo para outra conta PayZu, informada pela agência e pelo número, sem passar pelo Pix. É síncrona: &#x60;CONFIRMED&#x60; na resposta é dinheiro entregue. A tarifa é somada por cima. Num &#x60;502&#x60; sem resposta do banco parceiro, ou com recusa temporária, a transferência fica &#x60;REQUESTED&#x60; e só a mesma &#x60;Idempotency-Key&#x60; devolve a original; recusa definitiva deixa a transferência &#x60;FAILED&#x60;. Cota: 5 por minuto por credencial e 10 por conta.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.InternalTransfersApi;
import br.com.payzu.hub.api.InternalTransfersApi.*;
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

        InternalTransfersApi apiInstance = new InternalTransfersApi(defaultClient);
        CreateInternalTransfer createInternalTransfer = new CreateInternalTransfer(); // CreateInternalTransfer | 
        String idempotencyKey = "a4b8c2d6-1e3f-4a5b-9c7d-6e8f0a1b2c3d"; // String | Valor único por operação, de 1 a 255 caracteres ASCII visíveis, sem espaço. Repetir a chave com o mesmo valor e destino retorna a operação original; com outro valor ou destino, `409`. `comment`, `callbackUrl`, `externalRef` e `metadata` ficam fora da comparação. Vale por conta, sem expiração. Sem a chave, o pedido ainda é aceito, e a resposta traz `Deprecation` e `Sunset`; a partir de 1º de fevereiro de 2027, sem ela a resposta é `400 TRANSFER_MISSING_IDEMPOTENCY_KEY`. Se a operação da chave foi recusada, a repetição responde `409 TRANSFER_ALREADY_REFUSED`, e tentar de novo pede outra chave.
        try {
            APIPostInternalTransferRequest request = APIPostInternalTransferRequest.newBuilder()
                .createInternalTransfer(createInternalTransfer)
                .idempotencyKey(idempotencyKey)
                .build();
            InternalTransfer result = apiInstance.postInternalTransfer(request);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling InternalTransfersApi#postInternalTransfer");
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
| postInternalTransferRequest | [**APIPostInternalTransferRequest**](InternalTransfersApi.md#APIPostInternalTransferRequest)|-|-|

### Return type

[**InternalTransfer**](InternalTransfer.md)


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Transferência registrada. |  * Idempotent-Replayed - &#x60;true&#x60; quando a resposta é a repetição de uma operação que a mesma &#x60;Idempotency-Key&#x60; já tinha criado; o status não muda. Ausente quando a operação nasceu agora. <br>  * Deprecation - Só quando o pedido veio sem &#x60;Idempotency-Key&#x60; (RFC 9745): pedir sem a chave está descontinuado. Valor fixo, &#x60;@1796094000&#x60;. <br>  * Sunset - Só quando o pedido veio sem &#x60;Idempotency-Key&#x60; (RFC 8594): a partir desta data, o pedido sem a chave é &#x60;400&#x60;. Valor fixo, &#x60;Mon, 01 Feb 2027 03:00:00 GMT&#x60;. <br>  |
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

## postInternalTransferWithHttpInfo

> ApiResponse<InternalTransfer> postInternalTransferWithHttpInfo(postInternalTransferRequest)

Transferir para outra conta PayZu

Escopo: &#x60;INTERNAL_TRANSFER&#x60;.  Move saldo para outra conta PayZu, informada pela agência e pelo número, sem passar pelo Pix. É síncrona: &#x60;CONFIRMED&#x60; na resposta é dinheiro entregue. A tarifa é somada por cima. Num &#x60;502&#x60; sem resposta do banco parceiro, ou com recusa temporária, a transferência fica &#x60;REQUESTED&#x60; e só a mesma &#x60;Idempotency-Key&#x60; devolve a original; recusa definitiva deixa a transferência &#x60;FAILED&#x60;. Cota: 5 por minuto por credencial e 10 por conta.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.ApiResponse;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.InternalTransfersApi;
import br.com.payzu.hub.api.InternalTransfersApi.*;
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

        InternalTransfersApi apiInstance = new InternalTransfersApi(defaultClient);
        CreateInternalTransfer createInternalTransfer = new CreateInternalTransfer(); // CreateInternalTransfer | 
        String idempotencyKey = "a4b8c2d6-1e3f-4a5b-9c7d-6e8f0a1b2c3d"; // String | Valor único por operação, de 1 a 255 caracteres ASCII visíveis, sem espaço. Repetir a chave com o mesmo valor e destino retorna a operação original; com outro valor ou destino, `409`. `comment`, `callbackUrl`, `externalRef` e `metadata` ficam fora da comparação. Vale por conta, sem expiração. Sem a chave, o pedido ainda é aceito, e a resposta traz `Deprecation` e `Sunset`; a partir de 1º de fevereiro de 2027, sem ela a resposta é `400 TRANSFER_MISSING_IDEMPOTENCY_KEY`. Se a operação da chave foi recusada, a repetição responde `409 TRANSFER_ALREADY_REFUSED`, e tentar de novo pede outra chave.
        try {
            APIPostInternalTransferRequest request = APIPostInternalTransferRequest.newBuilder()
                .createInternalTransfer(createInternalTransfer)
                .idempotencyKey(idempotencyKey)
                .build();
            ApiResponse<InternalTransfer> response = apiInstance.postInternalTransferWithHttpInfo(request);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling InternalTransfersApi#postInternalTransfer");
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
| postInternalTransferRequest | [**APIPostInternalTransferRequest**](InternalTransfersApi.md#APIPostInternalTransferRequest)|-|-|

### Return type

ApiResponse<[**InternalTransfer**](InternalTransfer.md)>


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Transferência registrada. |  * Idempotent-Replayed - &#x60;true&#x60; quando a resposta é a repetição de uma operação que a mesma &#x60;Idempotency-Key&#x60; já tinha criado; o status não muda. Ausente quando a operação nasceu agora. <br>  * Deprecation - Só quando o pedido veio sem &#x60;Idempotency-Key&#x60; (RFC 9745): pedir sem a chave está descontinuado. Valor fixo, &#x60;@1796094000&#x60;. <br>  * Sunset - Só quando o pedido veio sem &#x60;Idempotency-Key&#x60; (RFC 8594): a partir desta data, o pedido sem a chave é &#x60;400&#x60;. Valor fixo, &#x60;Mon, 01 Feb 2027 03:00:00 GMT&#x60;. <br>  |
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


<a id="APIPostInternalTransferRequest"></a>
## APIPostInternalTransferRequest
### Properties

|     Name      |    Type       | Description   |     Notes    |
| ------------- | ------------- | ------------- | -------------|
| **createInternalTransfer** | [**CreateInternalTransfer**](CreateInternalTransfer.md) |  | |
| **idempotencyKey** | **String** | Valor único por operação, de 1 a 255 caracteres ASCII visíveis, sem espaço. Repetir a chave com o mesmo valor e destino retorna a operação original; com outro valor ou destino, &#x60;409&#x60;. &#x60;comment&#x60;, &#x60;callbackUrl&#x60;, &#x60;externalRef&#x60; e &#x60;metadata&#x60; ficam fora da comparação. Vale por conta, sem expiração. Sem a chave, o pedido ainda é aceito, e a resposta traz &#x60;Deprecation&#x60; e &#x60;Sunset&#x60;; a partir de 1º de fevereiro de 2027, sem ela a resposta é &#x60;400 TRANSFER_MISSING_IDEMPOTENCY_KEY&#x60;. Se a operação da chave foi recusada, a repetição responde &#x60;409 TRANSFER_ALREADY_REFUSED&#x60;, e tentar de novo pede outra chave. | [optional] |


