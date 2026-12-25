# PixApi

All URIs are relative to *https://api.hub.payzu.com.br/api/v1*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**postPixDecode**](PixApi.md#postPixDecode) | **POST** /transactions/pix/decode | Ler Pix copia e cola |
| [**postPixDecodeWithHttpInfo**](PixApi.md#postPixDecodeWithHttpInfo) | **POST** /transactions/pix/decode | Ler Pix copia e cola |
| [**postPixDestination**](PixApi.md#postPixDestination) | **POST** /transactions/pix/destination | Consultar destinatário |
| [**postPixDestinationWithHttpInfo**](PixApi.md#postPixDestinationWithHttpInfo) | **POST** /transactions/pix/destination | Consultar destinatário |
| [**postPixQrPayment**](PixApi.md#postPixQrPayment) | **POST** /transactions/pix/qr-payments | Pagar Pix copia e cola |
| [**postPixQrPaymentWithHttpInfo**](PixApi.md#postPixQrPaymentWithHttpInfo) | **POST** /transactions/pix/qr-payments | Pagar Pix copia e cola |



## postPixDecode

> DecodedQrCode postPixDecode(postPixDecodeRequest)

Ler Pix copia e cola

Escopo: &#x60;PIX_DICT_READ&#x60;.  Lê o código sem consultar o banco: não gasta cota, não diz quem é o titular e não paga nada. Código dinâmico traz só a &#x60;url&#x60;.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.PixApi;
import br.com.payzu.hub.api.PixApi.*;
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

        PixApi apiInstance = new PixApi(defaultClient);
        DecodeQrCode decodeQrCode = new DecodeQrCode(); // DecodeQrCode | 
        try {
            APIPostPixDecodeRequest request = APIPostPixDecodeRequest.newBuilder()
                .decodeQrCode(decodeQrCode)
                .build();
            DecodedQrCode result = apiInstance.postPixDecode(request);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling PixApi#postPixDecode");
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
| postPixDecodeRequest | [**APIPostPixDecodeRequest**](PixApi.md#APIPostPixDecodeRequest)|-|-|

### Return type

[**DecodedQrCode**](DecodedQrCode.md)


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Código lido. |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **413** | Corpo da requisição acima de 1 MiB. |  -  |
| **500** | Erro interno do servidor. |  -  |

## postPixDecodeWithHttpInfo

> ApiResponse<DecodedQrCode> postPixDecodeWithHttpInfo(postPixDecodeRequest)

Ler Pix copia e cola

Escopo: &#x60;PIX_DICT_READ&#x60;.  Lê o código sem consultar o banco: não gasta cota, não diz quem é o titular e não paga nada. Código dinâmico traz só a &#x60;url&#x60;.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.ApiResponse;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.PixApi;
import br.com.payzu.hub.api.PixApi.*;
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

        PixApi apiInstance = new PixApi(defaultClient);
        DecodeQrCode decodeQrCode = new DecodeQrCode(); // DecodeQrCode | 
        try {
            APIPostPixDecodeRequest request = APIPostPixDecodeRequest.newBuilder()
                .decodeQrCode(decodeQrCode)
                .build();
            ApiResponse<DecodedQrCode> response = apiInstance.postPixDecodeWithHttpInfo(request);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling PixApi#postPixDecode");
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
| postPixDecodeRequest | [**APIPostPixDecodeRequest**](PixApi.md#APIPostPixDecodeRequest)|-|-|

### Return type

ApiResponse<[**DecodedQrCode**](DecodedQrCode.md)>


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Código lido. |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **413** | Corpo da requisição acima de 1 MiB. |  -  |
| **500** | Erro interno do servidor. |  -  |


<a id="APIPostPixDecodeRequest"></a>
## APIPostPixDecodeRequest
### Properties

|     Name      |    Type       | Description   |     Notes    |
| ------------- | ------------- | ------------- | -------------|
| **decodeQrCode** | [**DecodeQrCode**](DecodeQrCode.md) |  | |



## postPixDestination

> PixDestination postPixDestination(postPixDestinationRequest)

Consultar destinatário

Escopo: &#x60;PIX_DICT_READ&#x60;.  Diz quem recebe antes de pagar: o titular e a instituição de uma chave Pix ou de um Pix copia e cola. Cota: 30 consultas por minuto por conta.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.PixApi;
import br.com.payzu.hub.api.PixApi.*;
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

        PixApi apiInstance = new PixApi(defaultClient);
        PixDestinationRequest pixDestinationRequest = new PixDestinationRequest(); // PixDestinationRequest | 
        try {
            APIPostPixDestinationRequest request = APIPostPixDestinationRequest.newBuilder()
                .pixDestinationRequest(pixDestinationRequest)
                .build();
            PixDestination result = apiInstance.postPixDestination(request);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling PixApi#postPixDestination");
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
| postPixDestinationRequest | [**APIPostPixDestinationRequest**](PixApi.md#APIPostPixDestinationRequest)|-|-|

### Return type

[**PixDestination**](PixDestination.md)


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Destinatário. |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **404** | Não encontrado, ou de outra conta. |  -  |
| **412** | Falta um passo antes desta operação. |  -  |
| **413** | Corpo da requisição acima de 1 MiB. |  -  |
| **422** | Recusa de regra de negócio. |  -  |
| **429** | Cota de requisições excedida. |  * Retry-After - Segundos até poder repetir. <br>  |
| **500** | Erro interno do servidor. |  -  |
| **502** | O banco parceiro não respondeu ou recusou. |  -  |
| **503** | Serviço de consulta ou limitador indisponível; nada foi feito. |  -  |

## postPixDestinationWithHttpInfo

> ApiResponse<PixDestination> postPixDestinationWithHttpInfo(postPixDestinationRequest)

Consultar destinatário

Escopo: &#x60;PIX_DICT_READ&#x60;.  Diz quem recebe antes de pagar: o titular e a instituição de uma chave Pix ou de um Pix copia e cola. Cota: 30 consultas por minuto por conta.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.ApiResponse;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.PixApi;
import br.com.payzu.hub.api.PixApi.*;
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

        PixApi apiInstance = new PixApi(defaultClient);
        PixDestinationRequest pixDestinationRequest = new PixDestinationRequest(); // PixDestinationRequest | 
        try {
            APIPostPixDestinationRequest request = APIPostPixDestinationRequest.newBuilder()
                .pixDestinationRequest(pixDestinationRequest)
                .build();
            ApiResponse<PixDestination> response = apiInstance.postPixDestinationWithHttpInfo(request);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling PixApi#postPixDestination");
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
| postPixDestinationRequest | [**APIPostPixDestinationRequest**](PixApi.md#APIPostPixDestinationRequest)|-|-|

### Return type

ApiResponse<[**PixDestination**](PixDestination.md)>


### Authorization

[BasicAuth](../README.md#BasicAuth), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Destinatário. |  -  |
| **400** | Requisição inválida. |  -  |
| **401** | Credencial ausente, inválida ou expirada. |  -  |
| **403** | Sem permissão: escopo, IP ou operação desabilitada. |  -  |
| **404** | Não encontrado, ou de outra conta. |  -  |
| **412** | Falta um passo antes desta operação. |  -  |
| **413** | Corpo da requisição acima de 1 MiB. |  -  |
| **422** | Recusa de regra de negócio. |  -  |
| **429** | Cota de requisições excedida. |  * Retry-After - Segundos até poder repetir. <br>  |
| **500** | Erro interno do servidor. |  -  |
| **502** | O banco parceiro não respondeu ou recusou. |  -  |
| **503** | Serviço de consulta ou limitador indisponível; nada foi feito. |  -  |


<a id="APIPostPixDestinationRequest"></a>
## APIPostPixDestinationRequest
### Properties

|     Name      |    Type       | Description   |     Notes    |
| ------------- | ------------- | ------------- | -------------|
| **pixDestinationRequest** | [**PixDestinationRequest**](PixDestinationRequest.md) |  | |



## postPixQrPayment

> Withdraw postPixQrPayment(postPixQrPaymentRequest)

Pagar Pix copia e cola

Escopo: &#x60;WITHDRAW&#x60;.  Paga um Pix copia e cola, estático ou dinâmico. É um saque: mesma resposta, mesmos limites, teto diário e cota, com a tarifa de pagamento de QR Code (&#x60;externalPayment&#x60; em limites). A &#x60;Idempotency-Key&#x60; também compara o código pago; em código dinâmico, o código é resolvido antes de conferir a repetição. A chave de destino vem mascarada. O acompanhamento é pelos webhooks &#x60;WITHDRAW_*&#x60; e pela consulta de saque, com &#x60;operation: EXTERNAL_PAYMENT&#x60;.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.PixApi;
import br.com.payzu.hub.api.PixApi.*;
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

        PixApi apiInstance = new PixApi(defaultClient);
        PayQrCode payQrCode = new PayQrCode(); // PayQrCode | 
        String idempotencyKey = "5f0c1d2e-8a7b-4c3d-9e1f-2a3b4c5d6e7f"; // String | Valor único por operação, de 1 a 255 caracteres ASCII visíveis, sem espaço. Repetir a chave com o mesmo código e o mesmo valor retorna a operação original; com outro código ou valor, `409`. `comment`, `callbackUrl`, `externalRef` e `metadata` ficam fora da comparação. Vale por conta, sem expiração. Sem a chave, o pedido ainda é aceito, e a resposta traz `Deprecation` e `Sunset`; a partir de 1º de fevereiro de 2027, sem ela a resposta é `400 WITHDRAW_MISSING_IDEMPOTENCY_KEY`. Se a operação da chave foi recusada, a repetição responde `409 WITHDRAW_ALREADY_REFUSED`, e tentar de novo pede outra chave.
        try {
            APIPostPixQrPaymentRequest request = APIPostPixQrPaymentRequest.newBuilder()
                .payQrCode(payQrCode)
                .idempotencyKey(idempotencyKey)
                .build();
            Withdraw result = apiInstance.postPixQrPayment(request);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling PixApi#postPixQrPayment");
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
| postPixQrPaymentRequest | [**APIPostPixQrPaymentRequest**](PixApi.md#APIPostPixQrPaymentRequest)|-|-|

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
| **201** | Pagamento registrado. |  * Idempotent-Replayed - &#x60;true&#x60; quando a resposta é a repetição de uma operação que a mesma &#x60;Idempotency-Key&#x60; já tinha criado; o status não muda. Ausente quando a operação nasceu agora. <br>  * Deprecation - Só quando o pedido veio sem &#x60;Idempotency-Key&#x60; (RFC 9745): pedir sem a chave está descontinuado. Valor fixo, &#x60;@1796094000&#x60;. <br>  * Sunset - Só quando o pedido veio sem &#x60;Idempotency-Key&#x60; (RFC 8594): a partir desta data, o pedido sem a chave é &#x60;400&#x60;. Valor fixo, &#x60;Mon, 01 Feb 2027 03:00:00 GMT&#x60;. <br>  |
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

## postPixQrPaymentWithHttpInfo

> ApiResponse<Withdraw> postPixQrPaymentWithHttpInfo(postPixQrPaymentRequest)

Pagar Pix copia e cola

Escopo: &#x60;WITHDRAW&#x60;.  Paga um Pix copia e cola, estático ou dinâmico. É um saque: mesma resposta, mesmos limites, teto diário e cota, com a tarifa de pagamento de QR Code (&#x60;externalPayment&#x60; em limites). A &#x60;Idempotency-Key&#x60; também compara o código pago; em código dinâmico, o código é resolvido antes de conferir a repetição. A chave de destino vem mascarada. O acompanhamento é pelos webhooks &#x60;WITHDRAW_*&#x60; e pela consulta de saque, com &#x60;operation: EXTERNAL_PAYMENT&#x60;.

### Example

```java
// Import classes:
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.ApiException;
import br.com.payzu.hub.ApiResponse;
import br.com.payzu.hub.Configuration;
import br.com.payzu.hub.model.*;
import br.com.payzu.hub.api.PixApi;
import br.com.payzu.hub.api.PixApi.*;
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

        PixApi apiInstance = new PixApi(defaultClient);
        PayQrCode payQrCode = new PayQrCode(); // PayQrCode | 
        String idempotencyKey = "5f0c1d2e-8a7b-4c3d-9e1f-2a3b4c5d6e7f"; // String | Valor único por operação, de 1 a 255 caracteres ASCII visíveis, sem espaço. Repetir a chave com o mesmo código e o mesmo valor retorna a operação original; com outro código ou valor, `409`. `comment`, `callbackUrl`, `externalRef` e `metadata` ficam fora da comparação. Vale por conta, sem expiração. Sem a chave, o pedido ainda é aceito, e a resposta traz `Deprecation` e `Sunset`; a partir de 1º de fevereiro de 2027, sem ela a resposta é `400 WITHDRAW_MISSING_IDEMPOTENCY_KEY`. Se a operação da chave foi recusada, a repetição responde `409 WITHDRAW_ALREADY_REFUSED`, e tentar de novo pede outra chave.
        try {
            APIPostPixQrPaymentRequest request = APIPostPixQrPaymentRequest.newBuilder()
                .payQrCode(payQrCode)
                .idempotencyKey(idempotencyKey)
                .build();
            ApiResponse<Withdraw> response = apiInstance.postPixQrPaymentWithHttpInfo(request);
            System.out.println("Status code: " + response.getStatusCode());
            System.out.println("Response headers: " + response.getHeaders());
            System.out.println("Response body: " + response.getData());
        } catch (ApiException e) {
            System.err.println("Exception when calling PixApi#postPixQrPayment");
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
| postPixQrPaymentRequest | [**APIPostPixQrPaymentRequest**](PixApi.md#APIPostPixQrPaymentRequest)|-|-|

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
| **201** | Pagamento registrado. |  * Idempotent-Replayed - &#x60;true&#x60; quando a resposta é a repetição de uma operação que a mesma &#x60;Idempotency-Key&#x60; já tinha criado; o status não muda. Ausente quando a operação nasceu agora. <br>  * Deprecation - Só quando o pedido veio sem &#x60;Idempotency-Key&#x60; (RFC 9745): pedir sem a chave está descontinuado. Valor fixo, &#x60;@1796094000&#x60;. <br>  * Sunset - Só quando o pedido veio sem &#x60;Idempotency-Key&#x60; (RFC 8594): a partir desta data, o pedido sem a chave é &#x60;400&#x60;. Valor fixo, &#x60;Mon, 01 Feb 2027 03:00:00 GMT&#x60;. <br>  |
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


<a id="APIPostPixQrPaymentRequest"></a>
## APIPostPixQrPaymentRequest
### Properties

|     Name      |    Type       | Description   |     Notes    |
| ------------- | ------------- | ------------- | -------------|
| **payQrCode** | [**PayQrCode**](PayQrCode.md) |  | |
| **idempotencyKey** | **String** | Valor único por operação, de 1 a 255 caracteres ASCII visíveis, sem espaço. Repetir a chave com o mesmo código e o mesmo valor retorna a operação original; com outro código ou valor, &#x60;409&#x60;. &#x60;comment&#x60;, &#x60;callbackUrl&#x60;, &#x60;externalRef&#x60; e &#x60;metadata&#x60; ficam fora da comparação. Vale por conta, sem expiração. Sem a chave, o pedido ainda é aceito, e a resposta traz &#x60;Deprecation&#x60; e &#x60;Sunset&#x60;; a partir de 1º de fevereiro de 2027, sem ela a resposta é &#x60;400 WITHDRAW_MISSING_IDEMPOTENCY_KEY&#x60;. Se a operação da chave foi recusada, a repetição responde &#x60;409 WITHDRAW_ALREADY_REFUSED&#x60;, e tentar de novo pede outra chave. | [optional] |


