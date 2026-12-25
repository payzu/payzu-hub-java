

# RefundCompletedEvent


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**refundId** | **String** | Identificador da devolução: o &#x60;id&#x60; dentro de &#x60;refunds&#x60;, na cobrança ou no depósito. |  |
|**paymentId** | **String** | Quando a devolução é de uma cobrança. |  [optional] |
|**depositId** | **String** | Quando a devolução é de um depósito. Vem um dos dois. |  [optional] |
|**status** | [**StatusEnum**](#StatusEnum) |  |  |
|**amount** | **Long** | O que volta ao pagador, em centavos. |  |
|**totalDebited** | **Long** | &#x60;amount&#x60; mais a tarifa de devolução, em centavos. |  |
|**endToEndId** | **String** | End-to-end do Pix de devolução, quando o banco parceiro informa. |  [optional] |
|**metadata** | **Map&lt;String, Object&gt;** | O &#x60;metadata&#x60; enviado na criação da cobrança. Só quando a devolução é de uma cobrança, e ele foi enviado e não está vazio. |  [optional] |
|**settledAt** | **String** | Só no &#x60;REFUND_COMPLETED&#x60;: quando o estorno foi concluído (ISO 8601), o mesmo &#x60;settledAt&#x60; do item em &#x60;refunds[]&#x60;. |  [optional] |
|**releasedAt** | **String** | Só no &#x60;REFUND_FAILED&#x60;: quando o valor voltou ao saldo (ISO 8601), o mesmo &#x60;releasedAt&#x60; do item em &#x60;refunds[]&#x60;. |  [optional] |
|**externalRef** | **String** | A &#x60;externalRef&#x60; enviada na criação da cobrança. Só quando a devolução é de uma cobrança e ela foi enviada. |  [optional] |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| SETTLED | &quot;SETTLED&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



