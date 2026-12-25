

# WithdrawCompletedEvent


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**withdrawId** | **String** | Identificador do saque: o mesmo &#x60;id&#x60; que a API retorna. Aceito em &#x60;GET /transactions/withdraw/{withdrawId}&#x60;. |  |
|**status** | [**StatusEnum**](#StatusEnum) |  |  |
|**operation** | [**OperationEnum**](#OperationEnum) | &#x60;WITHDRAW&#x60; (saque para chave) ou &#x60;EXTERNAL_PAYMENT&#x60; (pagamento de copia e cola). |  |
|**amount** | **Long** | O que chega ao destino, em centavos. |  |
|**serviceFee** | **Long** | Tarifa da operação, em centavos, somada por cima do &#x60;amount&#x60;. |  |
|**totalDebited** | **Long** | &#x60;amount + serviceFee&#x60;: o que saiu da conta. |  |
|**pixKey** | **String** | Chave de destino. No saque, a que você enviou; no pagamento de copia e cola, a do recebedor, mascarada quando é CPF, e-mail ou telefone. |  |
|**endToEndId** | **String** | End-to-end do Pix, quando o banco parceiro informa. |  [optional] |
|**failureCode** | [**FailureCodeEnum**](#FailureCodeEnum) | Só no &#x60;WITHDRAW_FAILED&#x60;: por que o saque falhou — &#x60;INVALID_DESTINATION&#x60;, &#x60;DESTINATION_REFUSED&#x60;, &#x60;LIMIT_EXCEEDED&#x60;, &#x60;TEMPORARY_FAILURE&#x60; ou &#x60;UNKNOWN&#x60;. O mesmo valor do &#x60;failureCode&#x60; da consulta. Num aviso anterior ao campo, reenviado depois, pode faltar: trate a ausência como &#x60;UNKNOWN&#x60;. |  [optional] |
|**externalRef** | **String** | A &#x60;externalRef&#x60; enviada na criação. Só quando enviada. |  [optional] |
|**metadata** | **Map&lt;String, Object&gt;** | O &#x60;metadata&#x60; enviado na criação. Só quando enviado e não vazio. |  [optional] |
|**idempotencyKey** | **String** | A &#x60;Idempotency-Key&#x60; do pedido. Só quando o pedido a trouxe. |  [optional] |
|**confirmedAt** | **String** | Só no &#x60;WITHDRAW_COMPLETED&#x60;: quando o dinheiro chegou ao destino (ISO 8601), o mesmo &#x60;confirmedAt&#x60; da consulta. |  [optional] |
|**failedAt** | **String** | Só no &#x60;WITHDRAW_FAILED&#x60;: quando o saque falhou e a reserva voltou ao saldo (ISO 8601), o mesmo &#x60;failedAt&#x60; da consulta. |  [optional] |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| CONFIRMED | &quot;CONFIRMED&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



## Enum: OperationEnum

| Name | Value |
|---- | -----|
| WITHDRAW | &quot;WITHDRAW&quot; |
| EXTERNAL_PAYMENT | &quot;EXTERNAL_PAYMENT&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



## Enum: FailureCodeEnum

| Name | Value |
|---- | -----|
| INVALID_DESTINATION | &quot;INVALID_DESTINATION&quot; |
| DESTINATION_REFUSED | &quot;DESTINATION_REFUSED&quot; |
| LIMIT_EXCEEDED | &quot;LIMIT_EXCEEDED&quot; |
| TEMPORARY_FAILURE | &quot;TEMPORARY_FAILURE&quot; |
| UNKNOWN | &quot;UNKNOWN&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



