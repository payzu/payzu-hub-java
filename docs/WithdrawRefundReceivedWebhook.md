

# WithdrawRefundReceivedWebhook


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**event** | [**EventEnum**](#EventEnum) | Evento. O mesmo de &#x60;X-Payzu-Event&#x60;. |  |
|**id** | **String** | Identificador da entrega, o mesmo de &#x60;X-Payzu-Delivery&#x60;. Igual em todas as tentativas e no reenvio. |  |
|**eventId** | **String** | Identificador do evento, o mesmo de &#x60;X-Payzu-Event-Id&#x60;. Igual em todos os destinos do mesmo evento, em todas as tentativas e no reenvio. Use para não processar o mesmo evento duas vezes. |  |
|**sentAt** | **OffsetDateTime** | Quando a primeira tentativa foi montada. Não muda na retentativa nem no reenvio. |  |
|**accountId** | **String** | Conta que produziu o evento. |  |
|**data** | [**WithdrawRefundReceivedEvent**](WithdrawRefundReceivedEvent.md) | Corpo do evento. |  |



## Enum: EventEnum

| Name | Value |
|---- | -----|
| WITHDRAW_REFUND_RECEIVED | &quot;WITHDRAW_REFUND_RECEIVED&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



