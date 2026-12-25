

# AccountBlockedEvent


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**status** | [**StatusEnum**](#StatusEnum) |  |  |
|**blockedOperations** | [**List&lt;BlockedOperationsEnum&gt;**](#List&lt;BlockedOperationsEnum&gt;) | O que a API recusa enquanto o bloqueio vigora. &#x60;PIX_IN&#x60; vale para a cobrança, e &#x60;PIX_OUT&#x60; para o saque, o pagamento de copia e cola e a devolução. Um bloqueio que a PayZu não reconhece prende as quatro. |  |
|**changedAt** | **OffsetDateTime** | Quando a situação da conta mudou. |  |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| SUSPENDED | &quot;SUSPENDED&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



## Enum: List&lt;BlockedOperationsEnum&gt;

| Name | Value |
|---- | -----|
| PIX_IN | &quot;PIX_IN&quot; |
| PIX_OUT | &quot;PIX_OUT&quot; |
| INTERNAL_TRANSFER_OUT | &quot;INTERNAL_TRANSFER_OUT&quot; |
| INTERNAL_TRANSFER_IN | &quot;INTERNAL_TRANSFER_IN&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



