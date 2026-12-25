# AccountApi

All URIs are relative to *https://api.hub.payzu.com.br/api/v1*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**getAccount**](AccountApi.md#getAccount) | **GET** /transactions/account | Consultar a conta |
| [**getAccountWithHttpInfo**](AccountApi.md#getAccountWithHttpInfo) | **GET** /transactions/account | Consultar a conta |
| [**getBalance**](AccountApi.md#getBalance) | **GET** /transactions/balance | Consultar saldo |
| [**getBalanceWithHttpInfo**](AccountApi.md#getBalanceWithHttpInfo) | **GET** /transactions/balance | Consultar saldo |
| [**getLimits**](AccountApi.md#getLimits) | **GET** /transactions/limits | Consultar limites e tarifas |
| [**getLimitsWithHttpInfo**](AccountApi.md#getLimitsWithHttpInfo) | **GET** /transactions/limits | Consultar limites e tarifas |
| [**getMetrics**](AccountApi.md#getMetrics) | **GET** /transactions/metrics | Consultar métricas |
| [**getMetricsWithHttpInfo**](AccountApi.md#getMetricsWithHttpInfo) | **GET** /transactions/metrics | Consultar métricas |
| [**getStatement**](AccountApi.md#getStatement) | **GET** /transactions/statement | Consultar extrato |
| [**getStatementWithHttpInfo**](AccountApi.md#getStatementWithHttpInfo) | **GET** /transactions/statement | Consultar extrato |



## getAccount

> MerchantAccount getAccount()

Consultar a conta

Retorna os dados da conta vinculada à credencial: identificador, situação operacional, operações bloqueadas, titular e dados bancários.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.AccountApi;
import br.com.payzu.hub.api.AccountApi.*;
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

        AccountApi apiInstance = new AccountApi(defaultClient);
        try {
            MerchantAccount result = apiInstance.getAccount();
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling AccountApi#getAccount");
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

[**MerchantAccount**](MerchantAccount.md)


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Dados da conta |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **500** | Erro interno do servidor. |  -  |

## getAccountWithHttpInfo

> ApiResponse<MerchantAccount> getAccountWithHttpInfo()

Consultar a conta

Retorna os dados da conta vinculada à credencial: identificador, situação operacional, operações bloqueadas, titular e dados bancários.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.ApiResponse;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.AccountApi;
import br.com.payzu.hub.api.AccountApi.*;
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

        AccountApi apiInstance = new AccountApi(defaultClient);
        try {
            ApiResponse<MerchantAccount> response = apiInstance.getAccountWithHttpInfo();
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling AccountApi#getAccount");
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

ApiResponse<[**MerchantAccount**](MerchantAccount.md)>


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Dados da conta |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **500** | Erro interno do servidor. |  -  |


## getBalance

> Balance getBalance()

Consultar saldo

Escopo: &#x60;STATEMENT_READ&#x60;.  Saldo disponível e bloqueado. &#x60;available&#x60; é o total das linhas do extrato.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.AccountApi;
import br.com.payzu.hub.api.AccountApi.*;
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

        AccountApi apiInstance = new AccountApi(defaultClient);
        try {
            Balance result = apiInstance.getBalance();
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling AccountApi#getBalance");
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

[**Balance**](Balance.md)


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Saldo. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **412** | Falta um passo antes desta operação. |  -  |
| **500** | Erro interno do servidor. |  -  |

## getBalanceWithHttpInfo

> ApiResponse<Balance> getBalanceWithHttpInfo()

Consultar saldo

Escopo: &#x60;STATEMENT_READ&#x60;.  Saldo disponível e bloqueado. &#x60;available&#x60; é o total das linhas do extrato.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.ApiResponse;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.AccountApi;
import br.com.payzu.hub.api.AccountApi.*;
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

        AccountApi apiInstance = new AccountApi(defaultClient);
        try {
            ApiResponse<Balance> response = apiInstance.getBalanceWithHttpInfo();
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling AccountApi#getBalance");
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

ApiResponse<[**Balance**](Balance.md)>


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Saldo. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **412** | Falta um passo antes desta operação. |  -  |
| **500** | Erro interno do servidor. |  -  |


## getLimits

> AccountLimits getLimits()

Consultar limites e tarifas

Escopo: &#x60;STATEMENT_READ&#x60;.  Limites, tarifas e tetos diários vigentes para a conta, já resolvidos. Valores em centavos e percentuais em basis points.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.AccountApi;
import br.com.payzu.hub.api.AccountApi.*;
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

        AccountApi apiInstance = new AccountApi(defaultClient);
        try {
            AccountLimits result = apiInstance.getLimits();
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling AccountApi#getLimits");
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

[**AccountLimits**](AccountLimits.md)


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Limites e tarifas. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **500** | Erro interno do servidor. |  -  |

## getLimitsWithHttpInfo

> ApiResponse<AccountLimits> getLimitsWithHttpInfo()

Consultar limites e tarifas

Escopo: &#x60;STATEMENT_READ&#x60;.  Limites, tarifas e tetos diários vigentes para a conta, já resolvidos. Valores em centavos e percentuais em basis points.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.ApiResponse;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.AccountApi;
import br.com.payzu.hub.api.AccountApi.*;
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

        AccountApi apiInstance = new AccountApi(defaultClient);
        try {
            ApiResponse<AccountLimits> response = apiInstance.getLimitsWithHttpInfo();
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling AccountApi#getLimits");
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

ApiResponse<[**AccountLimits**](AccountLimits.md)>


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Limites e tarifas. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **500** | Erro interno do servidor. |  -  |


## getMetrics

> AccountMetrics getMetrics(getMetricsRequest)

Consultar métricas

Escopo: &#x60;STATEMENT_READ&#x60;.  Números do período: cobranças, conversão, estornos, contestações, saques, depósitos e tarifas. Calculado a cada chamada, sem cache.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.AccountApi;
import br.com.payzu.hub.api.AccountApi.*;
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

        AccountApi apiInstance = new AccountApi(defaultClient);
        String dateFrom = "2026-09-01"; // String | Início do período. Sem `dateFrom` e `dateTo`, vale os últimos 30 dias.
        String dateTo = "2026-09-30"; // String | Fim do período. ISO 8601 ou `AAAA-MM-DD`.
        try {
            APIGetMetricsRequest request = APIGetMetricsRequest.newBuilder()
                .dateFrom(dateFrom)
                .dateTo(dateTo)
                .build();
            AccountMetrics result = apiInstance.getMetrics(request);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling AccountApi#getMetrics");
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
| getMetricsRequest | [**APIGetMetricsRequest**](AccountApi.md#APIGetMetricsRequest)|-|-|

### Return type

[**AccountMetrics**](AccountMetrics.md)


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Métricas do período. |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **500** | Erro interno do servidor. |  -  |

## getMetricsWithHttpInfo

> ApiResponse<AccountMetrics> getMetricsWithHttpInfo(getMetricsRequest)

Consultar métricas

Escopo: &#x60;STATEMENT_READ&#x60;.  Números do período: cobranças, conversão, estornos, contestações, saques, depósitos e tarifas. Calculado a cada chamada, sem cache.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.ApiResponse;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.AccountApi;
import br.com.payzu.hub.api.AccountApi.*;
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

        AccountApi apiInstance = new AccountApi(defaultClient);
        String dateFrom = "2026-09-01"; // String | Início do período. Sem `dateFrom` e `dateTo`, vale os últimos 30 dias.
        String dateTo = "2026-09-30"; // String | Fim do período. ISO 8601 ou `AAAA-MM-DD`.
        try {
            APIGetMetricsRequest request = APIGetMetricsRequest.newBuilder()
                .dateFrom(dateFrom)
                .dateTo(dateTo)
                .build();
            ApiResponse<AccountMetrics> response = apiInstance.getMetricsWithHttpInfo(request);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling AccountApi#getMetrics");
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
| getMetricsRequest | [**APIGetMetricsRequest**](AccountApi.md#APIGetMetricsRequest)|-|-|

### Return type

ApiResponse<[**AccountMetrics**](AccountMetrics.md)>


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Métricas do período. |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **500** | Erro interno do servidor. |  -  |


<a id="APIGetMetricsRequest"></a>
## APIGetMetricsRequest
### Properties

|     Name      |    Type       | Description   |     Notes    |
| ------------- | ------------- | ------------- | -------------|
| **dateFrom** | **String** | Início do período. Sem &#x60;dateFrom&#x60; e &#x60;dateTo&#x60;, vale os últimos 30 dias. | [optional] |
| **dateTo** | **String** | Fim do período. ISO 8601 ou &#x60;AAAA-MM-DD&#x60;. | [optional] |



## getStatement

> Statement getStatement(getStatementRequest)

Consultar extrato

Escopo: &#x60;STATEMENT_READ&#x60;.  Lançamentos que mexeram no saldo disponível, paginados por cursor. Cada linha é um lançamento, não uma operação: a cobrança paga entra já sem a tarifa e o saque entra como reserva de &#x60;amount + serviceFee&#x60;. Os filtros valem juntos, e parâmetro desconhecido responde &#x60;400&#x60;.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.AccountApi;
import br.com.payzu.hub.api.AccountApi.*;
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

        AccountApi apiInstance = new AccountApi(defaultClient);
        Long limit = 56L; // Long | Itens por página, de 1 a 100.
        String cursor = "cursor_example"; // String | `nextCursor` da página anterior.
        String dateFrom = "dateFrom_example"; // String | Início do período, sobre a data de criação. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília.
        String dateTo = "dateTo_example"; // String | Fim do período, sobre a data de criação. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília.
        Long amount = 56L; // Long | Valor em centavos, sem sinal. Casa a entrada e a saída desse valor, e também o valor bruto da operação.
        String endToEndId = "endToEndId_example"; // String | End-to-end do Pix.
        String document = "document_example"; // String | Documento de quem pagou; pontuação é ignorada. Nas saídas, busca na chave de destino.
        String name = "name_example"; // String | A partir de 2 caracteres, sem diferenciar maiúsculas. Nome de quem pagou nas entradas, chave nas saídas.
        String status = "PROCESSING"; // String | `PROCESSING`, `SETTLED` e `RETURNED` filtram pelo `status` da linha e trazem só as linhas com esse valor: em andamento, concluída, ou recusada ou cancelada, com o valor de volta ao saldo. Só linhas de saque, de pagamento de QR Code, de estorno e de transferência têm `status`. Com eles, a página pode vir com menos itens que o `limit`, ou vazia, e ainda trazer `nextCursor`. Os outros cinco filtram pelo estado da operação de origem, não pelo `status` da linha, e trazem todas as linhas dela. `PENDING`: cobrança aguardando pagamento ou saque sem desfecho. `COMPLETED`: cobrança paga, saque pago ou Pix recebido. `CANCELED`: cobrança vencida ou saque recusado. `REFUNDED`: cobrança com estorno concluído. `WAITING_FOR_REFUND`: cobrança com estorno em andamento. Com estes cinco, linhas de transferência e de contestação ficam de fora.
        String sortBy = "postedAt"; // String | Campo de ordenação.
        String sortDirection = "asc"; // String | Direção da ordenação.
        try {
            APIGetStatementRequest request = APIGetStatementRequest.newBuilder()
                .limit(limit)
                .cursor(cursor)
                .dateFrom(dateFrom)
                .dateTo(dateTo)
                .amount(amount)
                .endToEndId(endToEndId)
                .document(document)
                .name(name)
                .status(status)
                .sortBy(sortBy)
                .sortDirection(sortDirection)
                .build();
            Statement result = apiInstance.getStatement(request);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling AccountApi#getStatement");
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
| getStatementRequest | [**APIGetStatementRequest**](AccountApi.md#APIGetStatementRequest)|-|-|

### Return type

[**Statement**](Statement.md)


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Página do extrato. |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **500** | Erro interno do servidor. |  -  |

## getStatementWithHttpInfo

> ApiResponse<Statement> getStatementWithHttpInfo(getStatementRequest)

Consultar extrato

Escopo: &#x60;STATEMENT_READ&#x60;.  Lançamentos que mexeram no saldo disponível, paginados por cursor. Cada linha é um lançamento, não uma operação: a cobrança paga entra já sem a tarifa e o saque entra como reserva de &#x60;amount + serviceFee&#x60;. Os filtros valem juntos, e parâmetro desconhecido responde &#x60;400&#x60;.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.ApiResponse;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.AccountApi;
import br.com.payzu.hub.api.AccountApi.*;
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

        AccountApi apiInstance = new AccountApi(defaultClient);
        Long limit = 56L; // Long | Itens por página, de 1 a 100.
        String cursor = "cursor_example"; // String | `nextCursor` da página anterior.
        String dateFrom = "dateFrom_example"; // String | Início do período, sobre a data de criação. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília.
        String dateTo = "dateTo_example"; // String | Fim do período, sobre a data de criação. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília.
        Long amount = 56L; // Long | Valor em centavos, sem sinal. Casa a entrada e a saída desse valor, e também o valor bruto da operação.
        String endToEndId = "endToEndId_example"; // String | End-to-end do Pix.
        String document = "document_example"; // String | Documento de quem pagou; pontuação é ignorada. Nas saídas, busca na chave de destino.
        String name = "name_example"; // String | A partir de 2 caracteres, sem diferenciar maiúsculas. Nome de quem pagou nas entradas, chave nas saídas.
        String status = "PROCESSING"; // String | `PROCESSING`, `SETTLED` e `RETURNED` filtram pelo `status` da linha e trazem só as linhas com esse valor: em andamento, concluída, ou recusada ou cancelada, com o valor de volta ao saldo. Só linhas de saque, de pagamento de QR Code, de estorno e de transferência têm `status`. Com eles, a página pode vir com menos itens que o `limit`, ou vazia, e ainda trazer `nextCursor`. Os outros cinco filtram pelo estado da operação de origem, não pelo `status` da linha, e trazem todas as linhas dela. `PENDING`: cobrança aguardando pagamento ou saque sem desfecho. `COMPLETED`: cobrança paga, saque pago ou Pix recebido. `CANCELED`: cobrança vencida ou saque recusado. `REFUNDED`: cobrança com estorno concluído. `WAITING_FOR_REFUND`: cobrança com estorno em andamento. Com estes cinco, linhas de transferência e de contestação ficam de fora.
        String sortBy = "postedAt"; // String | Campo de ordenação.
        String sortDirection = "asc"; // String | Direção da ordenação.
        try {
            APIGetStatementRequest request = APIGetStatementRequest.newBuilder()
                .limit(limit)
                .cursor(cursor)
                .dateFrom(dateFrom)
                .dateTo(dateTo)
                .amount(amount)
                .endToEndId(endToEndId)
                .document(document)
                .name(name)
                .status(status)
                .sortBy(sortBy)
                .sortDirection(sortDirection)
                .build();
            ApiResponse<Statement> response = apiInstance.getStatementWithHttpInfo(request);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling AccountApi#getStatement");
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
| getStatementRequest | [**APIGetStatementRequest**](AccountApi.md#APIGetStatementRequest)|-|-|

### Return type

ApiResponse<[**Statement**](Statement.md)>


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Página do extrato. |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **500** | Erro interno do servidor. |  -  |


<a id="APIGetStatementRequest"></a>
## APIGetStatementRequest
### Properties

|     Name      |    Type       | Description   |     Notes    |
| ------------- | ------------- | ------------- | -------------|
| **limit** | **Long** | Itens por página, de 1 a 100. | [optional] |
| **cursor** | **String** | &#x60;nextCursor&#x60; da página anterior. | [optional] |
| **dateFrom** | **String** | Início do período, sobre a data de criação. ISO 8601 ou &#x60;AAAA-MM-DD&#x60;; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. | [optional] |
| **dateTo** | **String** | Fim do período, sobre a data de criação. ISO 8601 ou &#x60;AAAA-MM-DD&#x60;; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. | [optional] |
| **amount** | **Long** | Valor em centavos, sem sinal. Casa a entrada e a saída desse valor, e também o valor bruto da operação. | [optional] |
| **endToEndId** | **String** | End-to-end do Pix. | [optional] |
| **document** | **String** | Documento de quem pagou; pontuação é ignorada. Nas saídas, busca na chave de destino. | [optional] |
| **name** | **String** | A partir de 2 caracteres, sem diferenciar maiúsculas. Nome de quem pagou nas entradas, chave nas saídas. | [optional] |
| **status** | **String** | &#x60;PROCESSING&#x60;, &#x60;SETTLED&#x60; e &#x60;RETURNED&#x60; filtram pelo &#x60;status&#x60; da linha e trazem só as linhas com esse valor: em andamento, concluída, ou recusada ou cancelada, com o valor de volta ao saldo. Só linhas de saque, de pagamento de QR Code, de estorno e de transferência têm &#x60;status&#x60;. Com eles, a página pode vir com menos itens que o &#x60;limit&#x60;, ou vazia, e ainda trazer &#x60;nextCursor&#x60;. Os outros cinco filtram pelo estado da operação de origem, não pelo &#x60;status&#x60; da linha, e trazem todas as linhas dela. &#x60;PENDING&#x60;: cobrança aguardando pagamento ou saque sem desfecho. &#x60;COMPLETED&#x60;: cobrança paga, saque pago ou Pix recebido. &#x60;CANCELED&#x60;: cobrança vencida ou saque recusado. &#x60;REFUNDED&#x60;: cobrança com estorno concluído. &#x60;WAITING_FOR_REFUND&#x60;: cobrança com estorno em andamento. Com estes cinco, linhas de transferência e de contestação ficam de fora. | [optional] [enum: PROCESSING, SETTLED, RETURNED, PENDING, COMPLETED, CANCELED, REFUNDED, WAITING_FOR_REFUND] |
| **sortBy** | **String** | Campo de ordenação. | [optional] [enum: postedAt, createdAt] |
| **sortDirection** | **String** | Direção da ordenação. | [optional] [enum: asc, desc] |


