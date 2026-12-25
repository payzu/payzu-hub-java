

# InternalTransferSentEvent


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**transferId** | **String** | Identificador da transferência: o mesmo &#x60;id&#x60; que a API retorna, e o mesmo nas duas pontas. |  |
|**status** | [**StatusEnum**](#StatusEnum) |  |  |
|**amount** | **Long** | O que foi para o destino, em centavos. |  |
|**serviceFee** | **Long** | Tarifa, em centavos. |  |
|**totalDebited** | **Long** | &#x60;amount + serviceFee&#x60;: o que saiu da conta. |  |
|**destinationAccount** | [**InternalTransferSentEventDestinationAccount**](InternalTransferSentEventDestinationAccount.md) | Agência e número da conta que recebeu. |  |
|**externalRef** | **String** | A &#x60;externalRef&#x60; enviada na criação. Só quando enviada. |  [optional] |
|**metadata** | **Map&lt;String, Object&gt;** | O &#x60;metadata&#x60; enviado na criação. Só quando enviado e não vazio. |  [optional] |
|**idempotencyKey** | **String** | A &#x60;Idempotency-Key&#x60; do pedido. Só quando o pedido a trouxe. |  [optional] |
|**confirmedAt** | **String** | Quando o dinheiro chegou ao destino (ISO 8601), o mesmo &#x60;confirmedAt&#x60; da consulta. Sempre vem em aviso novo; pode faltar no reenvio de um aviso anterior ao campo. |  [optional] |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| CONFIRMED | &quot;CONFIRMED&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



