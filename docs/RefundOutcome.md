

# RefundOutcome


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** | Identificador do estorno. É o &#x60;refundId&#x60; dos webhooks &#x60;REFUND_COMPLETED&#x60; e &#x60;REFUND_FAILED&#x60;. |  |
|**status** | [**StatusEnum**](#StatusEnum) | &#x60;PROCESSING&#x60;: valor reservado e devolução a caminho. &#x60;SETTLED&#x60;: devolvido ao pagador. &#x60;RELEASED&#x60;: recusado, com o valor de volta ao saldo. |  |
|**amount** | **Long** | Valor devolvido ao pagador. Em centavos. |  |
|**serviceFee** | **Long** | Tarifa do estorno. Em centavos. |  |
|**totalDebited** | **Long** | &#x60;amount + serviceFee&#x60;: o que sai da conta. Em centavos. |  |
|**endToEndId** | **String** | End-to-end do Pix de devolução. &#x60;null&#x60; até concluir. |  |
|**rejectedReason** | **String** | Mensagem fixa, para exibir, preenchida quando o banco recusou o estorno. |  |
|**requestedAt** | **OffsetDateTime** | Quando o estorno foi pedido. ISO 8601, UTC. |  |
|**settledAt** | **OffsetDateTime** | Quando o estorno foi concluído. &#x60;null&#x60; até concluir. |  |
|**releasedAt** | **OffsetDateTime** | Quando o valor voltou ao saldo, após recusa. &#x60;null&#x60; se não houve recusa. |  |
|**idempotencyKey** | **String** | &#x60;Idempotency-Key&#x60; do pedido, como veio. &#x60;null&#x60; quando o pedido não a enviou. |  |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| PROCESSING | &quot;PROCESSING&quot; |
| SETTLED | &quot;SETTLED&quot; |
| RELEASED | &quot;RELEASED&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



