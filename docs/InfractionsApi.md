# InfractionsApi

All URIs are relative to *https://api.hub.payzu.com.br/api/v1*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**getInfraction**](InfractionsApi.md#getInfraction) | **GET** /transactions/infractions/{protocol} | Consultar contestação MED |
| [**getInfractionWithHttpInfo**](InfractionsApi.md#getInfractionWithHttpInfo) | **GET** /transactions/infractions/{protocol} | Consultar contestação MED |
| [**getInfractions**](InfractionsApi.md#getInfractions) | **GET** /transactions/infractions | Listar contestações MED |
| [**getInfractionsWithHttpInfo**](InfractionsApi.md#getInfractionsWithHttpInfo) | **GET** /transactions/infractions | Listar contestações MED |



## getInfraction

> Infraction getInfraction(getInfractionRequest)

Consultar contestação MED

Escopo: &#x60;INFRACTION_READ&#x60;.  Contestação pelo protocolo, que vem no webhook &#x60;INFRACTION_OPENED&#x60;.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.InfractionsApi;
import br.com.payzu.hub.api.InfractionsApi.*;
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

        InfractionsApi apiInstance = new InfractionsApi(defaultClient);
        String protocol = "b1c2d3e4-5f60-4a7b-8c9d-0e1f2a3b4c5d"; // String | Protocolo da contestação.
        try {
            APIGetInfractionRequest request = APIGetInfractionRequest.newBuilder()
                .protocol(protocol)
                .build();
            Infraction result = apiInstance.getInfraction(request);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling InfractionsApi#getInfraction");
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
| getInfractionRequest | [**APIGetInfractionRequest**](InfractionsApi.md#APIGetInfractionRequest)|-|-|

### Return type

[**Infraction**](Infraction.md)


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Contestação. |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **404** | Não encontrado, ou de outra conta. |  -  |
| **500** | Erro interno do servidor. |  -  |

## getInfractionWithHttpInfo

> ApiResponse<Infraction> getInfractionWithHttpInfo(getInfractionRequest)

Consultar contestação MED

Escopo: &#x60;INFRACTION_READ&#x60;.  Contestação pelo protocolo, que vem no webhook &#x60;INFRACTION_OPENED&#x60;.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.ApiResponse;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.InfractionsApi;
import br.com.payzu.hub.api.InfractionsApi.*;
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

        InfractionsApi apiInstance = new InfractionsApi(defaultClient);
        String protocol = "b1c2d3e4-5f60-4a7b-8c9d-0e1f2a3b4c5d"; // String | Protocolo da contestação.
        try {
            APIGetInfractionRequest request = APIGetInfractionRequest.newBuilder()
                .protocol(protocol)
                .build();
            ApiResponse<Infraction> response = apiInstance.getInfractionWithHttpInfo(request);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling InfractionsApi#getInfraction");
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
| getInfractionRequest | [**APIGetInfractionRequest**](InfractionsApi.md#APIGetInfractionRequest)|-|-|

### Return type

ApiResponse<[**Infraction**](Infraction.md)>


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Contestação. |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **404** | Não encontrado, ou de outra conta. |  -  |
| **500** | Erro interno do servidor. |  -  |


<a id="APIGetInfractionRequest"></a>
## APIGetInfractionRequest
### Properties

|     Name      |    Type       | Description   |     Notes    |
| ------------- | ------------- | ------------- | -------------|
| **protocol** | **String** | Protocolo da contestação. | |



## getInfractions

> InfractionList getInfractions(getInfractionsRequest)

Listar contestações MED

Escopo: &#x60;INFRACTION_READ&#x60;.  Contestações abertas contra a conta, da mais recente para a mais antiga pela data de abertura, paginadas por cursor. A resposta a uma contestação é feita no painel.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.InfractionsApi;
import br.com.payzu.hub.api.InfractionsApi.*;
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

        InfractionsApi apiInstance = new InfractionsApi(defaultClient);
        Long limit = 56L; // Long | Itens por página, de 1 a 100.
        String cursor = "cursor_example"; // String | `nextCursor` da página anterior.
        String dateFrom = "dateFrom_example"; // String | Início do período, sobre a data de abertura. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília.
        String dateTo = "dateTo_example"; // String | Fim do período, sobre a data de abertura. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília.
        String status = "OPEN"; // String | Um estado exato. Com `status`, o `open` é ignorado.
        Boolean open = true; // Boolean | `true` traz só as que ainda correm: todo estado que não é `CLOSED` nem `CANCELLED`.
        String type = "REFUND_REQUEST"; // String | Motivo alegado.
        String analysisResult = "AGREED"; // String | Desfecho.
        String sortDirection = "asc"; // String | O sentido da ordem pela data da lista: `desc` (padrão) do mais recente para o mais antigo, `asc` do mais antigo para o mais recente. O desempate é pelo identificador, no mesmo sentido.
        try {
            APIGetInfractionsRequest request = APIGetInfractionsRequest.newBuilder()
                .limit(limit)
                .cursor(cursor)
                .dateFrom(dateFrom)
                .dateTo(dateTo)
                .status(status)
                .open(open)
                .type(type)
                .analysisResult(analysisResult)
                .sortDirection(sortDirection)
                .build();
            InfractionList result = apiInstance.getInfractions(request);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling InfractionsApi#getInfractions");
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
| getInfractionsRequest | [**APIGetInfractionsRequest**](InfractionsApi.md#APIGetInfractionsRequest)|-|-|

### Return type

[**InfractionList**](InfractionList.md)


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Página de contestações. |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **500** | Erro interno do servidor. |  -  |

## getInfractionsWithHttpInfo

> ApiResponse<InfractionList> getInfractionsWithHttpInfo(getInfractionsRequest)

Listar contestações MED

Escopo: &#x60;INFRACTION_READ&#x60;.  Contestações abertas contra a conta, da mais recente para a mais antiga pela data de abertura, paginadas por cursor. A resposta a uma contestação é feita no painel.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.ApiResponse;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.InfractionsApi;
import br.com.payzu.hub.api.InfractionsApi.*;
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

        InfractionsApi apiInstance = new InfractionsApi(defaultClient);
        Long limit = 56L; // Long | Itens por página, de 1 a 100.
        String cursor = "cursor_example"; // String | `nextCursor` da página anterior.
        String dateFrom = "dateFrom_example"; // String | Início do período, sobre a data de abertura. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília.
        String dateTo = "dateTo_example"; // String | Fim do período, sobre a data de abertura. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília.
        String status = "OPEN"; // String | Um estado exato. Com `status`, o `open` é ignorado.
        Boolean open = true; // Boolean | `true` traz só as que ainda correm: todo estado que não é `CLOSED` nem `CANCELLED`.
        String type = "REFUND_REQUEST"; // String | Motivo alegado.
        String analysisResult = "AGREED"; // String | Desfecho.
        String sortDirection = "asc"; // String | O sentido da ordem pela data da lista: `desc` (padrão) do mais recente para o mais antigo, `asc` do mais antigo para o mais recente. O desempate é pelo identificador, no mesmo sentido.
        try {
            APIGetInfractionsRequest request = APIGetInfractionsRequest.newBuilder()
                .limit(limit)
                .cursor(cursor)
                .dateFrom(dateFrom)
                .dateTo(dateTo)
                .status(status)
                .open(open)
                .type(type)
                .analysisResult(analysisResult)
                .sortDirection(sortDirection)
                .build();
            ApiResponse<InfractionList> response = apiInstance.getInfractionsWithHttpInfo(request);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling InfractionsApi#getInfractions");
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
| getInfractionsRequest | [**APIGetInfractionsRequest**](InfractionsApi.md#APIGetInfractionsRequest)|-|-|

### Return type

ApiResponse<[**InfractionList**](InfractionList.md)>


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Página de contestações. |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **500** | Erro interno do servidor. |  -  |


<a id="APIGetInfractionsRequest"></a>
## APIGetInfractionsRequest
### Properties

|     Name      |    Type       | Description   |     Notes    |
| ------------- | ------------- | ------------- | -------------|
| **limit** | **Long** | Itens por página, de 1 a 100. | [optional] |
| **cursor** | **String** | &#x60;nextCursor&#x60; da página anterior. | [optional] |
| **dateFrom** | **String** | Início do período, sobre a data de abertura. ISO 8601 ou &#x60;AAAA-MM-DD&#x60;; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. | [optional] |
| **dateTo** | **String** | Fim do período, sobre a data de abertura. ISO 8601 ou &#x60;AAAA-MM-DD&#x60;; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. | [optional] |
| **status** | **String** | Um estado exato. Com &#x60;status&#x60;, o &#x60;open&#x60; é ignorado. | [optional] [enum: OPEN, ACKNOWLEDGED, DEFENDED, ANSWERED, WAITING_PSP, WAITING_ADJUSTMENTS, CANCELLED, CLOSED] |
| **open** | **Boolean** | &#x60;true&#x60; traz só as que ainda correm: todo estado que não é &#x60;CLOSED&#x60; nem &#x60;CANCELLED&#x60;. | [optional] |
| **type** | **String** | Motivo alegado. | [optional] [enum: REFUND_REQUEST, FRAUD, REFUND_CANCELLED] |
| **analysisResult** | **String** | Desfecho. | [optional] [enum: AGREED, DISAGREED] |
| **sortDirection** | **String** | O sentido da ordem pela data da lista: &#x60;desc&#x60; (padrão) do mais recente para o mais antigo, &#x60;asc&#x60; do mais antigo para o mais recente. O desempate é pelo identificador, no mesmo sentido. | [optional] [enum: asc, desc] |


