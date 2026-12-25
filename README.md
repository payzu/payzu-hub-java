# PayZu Conta Hub para Java

SDK oficial da API PayZu Conta Hub: cobranças e saques Pix, chaves, transferências, extrato, infrações e webhooks.

IA: leia o [AGENTS.md](https://github.com/payzu/payzu-hub-java/blob/main/AGENTS.md).

## Instalação

```xml
<dependency>
  <groupId>br.com.payzu</groupId>
  <artifactId>payzu-hub</artifactId>
  <version>0.1.1</version>
</dependency>
```

Java 11 ou superior.

## Primeira chamada

```java
import br.com.payzu.hub.ApiClient;
import br.com.payzu.hub.api.ChargesApi;
import br.com.payzu.hub.model.CreatePayment;
import br.com.payzu.hub.model.CreatePaymentCustomer;
import br.com.payzu.hub.model.Payment;

public class Example {
  public static void main(String[] args) throws Exception {
    ApiClient client = new ApiClient();
    client.updateBaseUri("https://api.hub.payzu.com.br/api/v1");
    client.setRequestInterceptor(
        request -> request.header("Authorization", "Bearer " + System.getenv("PAYZU_TOKEN")));

    var request = new CreatePayment()
        .amount(1500L)
        .method(CreatePayment.MethodEnum.PIX)
        .externalRef("pedido-1234")
        .customer(new CreatePaymentCustomer().name("Maria Silva").document("52998224725"));

    Payment payment = new ChargesApi(client).postPayment(request, "pedido-1234");
    System.out.println(payment.getId() + " " + payment.getPix().getQrCodeText());
  }
}
```

Valores são inteiros em centavos: `9990` é R$ 99,90.

## Ambientes

| Ambiente | Endereço |
|---|---|
| Produção | `https://api.hub.payzu.com.br/api/v1` |

Não há ambiente de teste: toda chamada age na conta de verdade.

## Erros

```java
try {
  // chamada
} catch (ApiException error) {
  System.err.println(error.getCode() + " " + error.getResponseBody());
}
```

Decida pelo código, que não muda, e não pela mensagem.

## Classes

`AuthenticationApi`, `ChargesApi`, `WithdrawalsApi`, `PixApi`, `PixKeysApi`, `InternalTransfersApi`, `DepositsApi`, `AccountApi`, `InfractionsApi`, `WebhooksApi`, `StatusApi`.

As operações e os campos de cada uma estão em [docs](https://github.com/payzu/payzu-hub-java/tree/main/docs).

## Documentação

[docs.payzu.com.br](https://docs.payzu.com.br)

## Licença

MIT
