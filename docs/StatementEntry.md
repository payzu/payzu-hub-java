

# StatementEntry


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** | Identificador da linha. Serve só como cursor da paginação. |  |
|**amount** | **Long** | Valor com sinal: positivo entrou, negativo saiu. Em centavos. |  |
|**balanceAfter** | **Long** | Saldo disponível depois da linha. Em centavos. |  |
|**description** | **String** | Rótulo curto, para exibir. É o texto de quando a linha foi registrada, e não muda depois; o estado atual está em &#x60;status&#x60;. |  |
|**endToEndId** | **String** | Identificador end-to-end do Pix de origem, inclusive em devolução e MED. &#x60;null&#x60; quando não se aplica. |  |
|**infractionProtocol** | **String** | Protocolo da contestação, nas linhas de MED. |  |
|**gross** | **Long** | Valor cheio da operação. No recebimento, o que o pagador pagou; no saque, o que chegou ao destino. Em centavos. |  |
|**fee** | **Long** | Tarifa da operação. Em centavos. |  |
|**status** | [**StatusEnum**](#StatusEnum) | Estado atual da operação, em saque, devolução e transferência: &#x60;PROCESSING&#x60; em andamento, &#x60;SETTLED&#x60; concluída, &#x60;RETURNED&#x60; recusada com o valor de volta. &#x60;null&#x60; nas demais. |  |
|**statusReason** | **String** | Mensagem fixa, para exibir, quando o banco parceiro recusou aprovar o saque e o valor segue reservado. &#x60;null&#x60; nas outras linhas. |  |
|**statusAt** | **OffsetDateTime** | Quando a operação concluiu ou voltou. |  |
|**payoutOperation** | [**PayoutOperationEnum**](#PayoutOperationEnum) | Nas linhas de saque: &#x60;WITHDRAW&#x60; (saque para chave) ou &#x60;EXTERNAL_PAYMENT&#x60; (pagamento de QR Code). |  |
|**counterparty** | [**StatementEntryCounterparty**](StatementEntryCounterparty.md) | Com quem foi a operação. &#x60;null&#x60; onde não há outra parte, como nas linhas de infração MED. |  |
|**postedAt** | **OffsetDateTime** | Quando o dinheiro se moveu. |  |
|**failureCode** | [**FailureCodeEnum**](#FailureCodeEnum) | Categoria da falha do saque ou pagamento de QR Code; nulo quando não falhou. |  |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| PROCESSING | &quot;PROCESSING&quot; |
| SETTLED | &quot;SETTLED&quot; |
| RETURNED | &quot;RETURNED&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



## Enum: PayoutOperationEnum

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



