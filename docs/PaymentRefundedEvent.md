

# PaymentRefundedEvent


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**paymentId** | **String** | Identificador da cobrança: o mesmo &#x60;id&#x60; que a API retorna. Aceito em &#x60;GET /transactions/payment/{paymentId}&#x60;. |  |
|**status** | [**StatusEnum**](#StatusEnum) |  |  |
|**amount** | **Long** | Valor cobrado, em centavos. |  |
|**serviceFee** | **Long** | Tarifa do recebimento, em centavos. |  |
|**netAmount** | **Long** | &#x60;amount − serviceFee&#x60;: o que foi creditado no recebimento. |  |
|**debitedAmount** | **Long** | O que saiu da conta, o valor cheio, em centavos. |  |
|**endToEndId** | **String** | End-to-end do Pix, quando o banco parceiro informa. |  [optional] |
|**metadata** | **Map&lt;String, Object&gt;** | O &#x60;metadata&#x60; enviado na criação. Só quando enviado e não vazio. |  [optional] |
|**externalRef** | **String** | A &#x60;externalRef&#x60; enviada na criação. Só quando enviada. |  [optional] |
|**paidAt** | **String** | Só no &#x60;PAYMENT_PAID&#x60;: quando a cobrança foi paga (ISO 8601), o mesmo &#x60;paidAt&#x60; da consulta. |  [optional] |
|**refundedAt** | **String** | Só no &#x60;PAYMENT_REFUNDED&#x60;: quando o valor inteiro voltou ao pagador (ISO 8601), o mesmo &#x60;refundedAt&#x60; da consulta. |  [optional] |
|**payer** | [**PaymentPaidEventPayer**](PaymentPaidEventPayer.md) | Só no &#x60;PAYMENT_PAID&#x60;: quem de fato pagou, como o banco informou, com o documento mascarado. O mesmo &#x60;payer&#x60; da consulta. Some quando o banco não informou nada. |  [optional] |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| REFUNDED | &quot;REFUNDED&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



