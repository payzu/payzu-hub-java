

# AccountUnblockedEvent


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**status** | [**StatusEnum**](#StatusEnum) |  |  |
|**blockedOperations** | **List&lt;String&gt;** | Sempre vazia: nenhuma operação fica recusada. |  |
|**changedAt** | **OffsetDateTime** | Quando a situação da conta mudou. |  |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| ACTIVE | &quot;ACTIVE&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



