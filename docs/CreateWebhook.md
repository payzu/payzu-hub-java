

# CreateWebhook


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**url** | **String** | URL HTTPS pública do endpoint. Até 2048 caracteres. |  |
|**events** | [**List&lt;EventsEnum&gt;**](#List&lt;EventsEnum&gt;) | Eventos que o endpoint recebe. Ao menos um. |  |
|**isActive** | **Boolean** | Se o endpoint recebe avisos. |  [optional] |



## Enum: List&lt;EventsEnum&gt;

| Name | Value |
|---- | -----|
| PAYMENT_CREATED | &quot;PAYMENT_CREATED&quot; |
| PAYMENT_PAID | &quot;PAYMENT_PAID&quot; |
| PAYMENT_REFUNDED | &quot;PAYMENT_REFUNDED&quot; |
| PAYMENT_EXPIRED | &quot;PAYMENT_EXPIRED&quot; |
| WITHDRAW_CREATED | &quot;WITHDRAW_CREATED&quot; |
| WITHDRAW_COMPLETED | &quot;WITHDRAW_COMPLETED&quot; |
| WITHDRAW_FAILED | &quot;WITHDRAW_FAILED&quot; |
| INFRACTION_OPENED | &quot;INFRACTION_OPENED&quot; |
| INFRACTION_CLOSED | &quot;INFRACTION_CLOSED&quot; |
| INFRACTION_DEADLINE | &quot;INFRACTION_DEADLINE&quot; |
| DEPOSIT_RECEIVED | &quot;DEPOSIT_RECEIVED&quot; |
| REFUND_COMPLETED | &quot;REFUND_COMPLETED&quot; |
| REFUND_FAILED | &quot;REFUND_FAILED&quot; |
| ACCOUNT_BLOCKED | &quot;ACCOUNT_BLOCKED&quot; |
| ACCOUNT_UNBLOCKED | &quot;ACCOUNT_UNBLOCKED&quot; |
| INTERNAL_TRANSFER_SENT | &quot;INTERNAL_TRANSFER_SENT&quot; |
| INTERNAL_TRANSFER_RECEIVED | &quot;INTERNAL_TRANSFER_RECEIVED&quot; |
| WITHDRAW_REFUND_RECEIVED | &quot;WITHDRAW_REFUND_RECEIVED&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



