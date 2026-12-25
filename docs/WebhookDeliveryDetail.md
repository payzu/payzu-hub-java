

# WebhookDeliveryDetail


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** | Identificador da entrega. É o &#x60;X-Payzu-Delivery&#x60; e o &#x60;id&#x60; do corpo do aviso. |  |
|**event** | [**EventEnum**](#EventEnum) | Evento avisado. |  |
|**status** | [**StatusEnum**](#StatusEnum) | &#x60;PENDING&#x60;: ainda não foi tentada. &#x60;DELIVERED&#x60;: o seu endpoint respondeu &#x60;2xx&#x60;. &#x60;FAILED&#x60;: falhou e será tentada de novo. &#x60;ABANDONED&#x60;: a fila desistiu depois de 10 tentativas. |  |
|**attempts** | **Long** | Tentativas feitas até agora, contando os reenvios. |  |
|**responseCode** | **Long** | Status HTTP que o seu endpoint devolveu na última tentativa. &#x60;null&#x60; quando ele não chegou a responder. |  |
|**webhookId** | **String** | Webhook cadastrado que recebeu o aviso. &#x60;null&#x60; quando a entrega foi para a &#x60;callbackUrl&#x60; da operação. |  |
|**webhookUrl** | **String** | Para onde o aviso foi: a URL do webhook ou a &#x60;callbackUrl&#x60; da operação. |  |
|**triggedBy** | **String** | Identificador interno da operação que gerou o aviso: cobrança, saque, transferência, depósito ou infração. |  |
|**createdAt** | **OffsetDateTime** | Quando a entrega foi criada. |  |
|**deliveredAt** | **OffsetDateTime** | Quando o seu endpoint recebeu pela primeira vez. O reenvio não muda. &#x60;null&#x60; enquanto não foi entregue. |  |
|**payload** | **Object** | Corpo do aviso como foi enviado; é ele que o reenvio manda de novo. Passado o prazo de retenção depois do fim da entrega, vem mascarado, com a chave &#x60;_purgedAt&#x60;, e deixa de ser reenviável. |  |
|**responseBody** | **String** | Trecho da resposta do seu endpoint na última tentativa, até 500 caracteres, ou o motivo da falha quando ele não respondeu. &#x60;null&#x60; antes da primeira tentativa. |  |



## Enum: EventEnum

| Name | Value |
|---- | -----|
| PAYMENT_CREATED | &quot;PAYMENT_CREATED&quot; |
| PAYMENT_PAID | &quot;PAYMENT_PAID&quot; |
| PAYMENT_REFUNDED | &quot;PAYMENT_REFUNDED&quot; |
| PAYMENT_EXPIRED | &quot;PAYMENT_EXPIRED&quot; |
| WITHDRAW_CREATED | &quot;WITHDRAW_CREATED&quot; |
| WITHDRAW_COMPLETED | &quot;WITHDRAW_COMPLETED&quot; |
| WITHDRAW_FAILED | &quot;WITHDRAW_FAILED&quot; |
| REFUND_COMPLETED | &quot;REFUND_COMPLETED&quot; |
| REFUND_FAILED | &quot;REFUND_FAILED&quot; |
| DEPOSIT_RECEIVED | &quot;DEPOSIT_RECEIVED&quot; |
| INFRACTION_OPENED | &quot;INFRACTION_OPENED&quot; |
| INFRACTION_CLOSED | &quot;INFRACTION_CLOSED&quot; |
| INFRACTION_DEADLINE | &quot;INFRACTION_DEADLINE&quot; |
| ACCOUNT_BLOCKED | &quot;ACCOUNT_BLOCKED&quot; |
| ACCOUNT_UNBLOCKED | &quot;ACCOUNT_UNBLOCKED&quot; |
| INTERNAL_TRANSFER_SENT | &quot;INTERNAL_TRANSFER_SENT&quot; |
| INTERNAL_TRANSFER_RECEIVED | &quot;INTERNAL_TRANSFER_RECEIVED&quot; |
| WITHDRAW_REFUND_RECEIVED | &quot;WITHDRAW_REFUND_RECEIVED&quot; |
| DEPOSIT_RELEASED | &quot;DEPOSIT_RELEASED&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| PENDING | &quot;PENDING&quot; |
| DELIVERED | &quot;DELIVERED&quot; |
| FAILED | &quot;FAILED&quot; |
| ABANDONED | &quot;ABANDONED&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



