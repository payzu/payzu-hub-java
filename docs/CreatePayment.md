

# CreatePayment


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**amount** | **Long** | Valor da cobrança, inteiro positivo. &#x60;1500&#x60; &#x3D; R$ 15,00. Em centavos. |  |
|**method** | [**MethodEnum**](#MethodEnum) | Meio de pagamento. Hoje só &#x60;PIX&#x60;. |  |
|**description** | **String** | Texto exibido para quem paga. |  [optional] |
|**externalRef** | **String** | Sua referência para a cobrança, única na conta. Repetir com os mesmos dados devolve a cobrança existente com &#x60;200&#x60;; com dados diferentes, &#x60;409&#x60;. |  [optional] |
|**customer** | [**CreatePaymentCustomer**](CreatePaymentCustomer.md) | Quem vai pagar. |  |
|**metadata** | **Map&lt;String, Object&gt;** | Objeto livre devolvido como veio nos webhooks &#x60;PAYMENT_*&#x60; desta cobrança. Até 20 chaves e 4 KB. |  [optional] |
|**expiresIn** | **Long** | Por quantos segundos o QR vale, de 300 (5 minutos) a 86400 (24 horas). Sem ele, a validade é a padrão da conta. A validade de fato sai em &#x60;expiresAt&#x60;. |  [optional] |
|**callbackUrl** | **String** | URL HTTPS pública que recebe todos os avisos desta operação, além dos endpoints cadastrados. Até 2048 caracteres. Exige o segredo de callback da conta. |  [optional] |



## Enum: MethodEnum

| Name | Value |
|---- | -----|
| PIX | &quot;PIX&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



