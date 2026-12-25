

# MerchantAccount


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** | Identificador da conta, o mesmo accountId dos avisos. |  |
|**status** | [**StatusEnum**](#StatusEnum) | Situação operacional da conta. |  |
|**blockedOperations** | [**List&lt;BlockedOperationsEnum&gt;**](#List&lt;BlockedOperationsEnum&gt;) | Operações recusadas enquanto houver bloqueio do banco parceiro. |  |
|**heldByStaff** | **Boolean** | Indica se a PayZu retém a conta para análise. |  |
|**holder** | [**MerchantAccountHolder**](MerchantAccountHolder.md) | Titular da conta. |  |
|**bank** | [**MerchantAccountBank**](MerchantAccountBank.md) | Instituição onde a conta está aberta. |  |
|**branch** | **String** | Agência da conta. |  |
|**number** | **String** | Número da conta. |  |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| ACTIVE | &quot;ACTIVE&quot; |
| SUSPENDED | &quot;SUSPENDED&quot; |
| INACTIVE | &quot;INACTIVE&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



## Enum: List&lt;BlockedOperationsEnum&gt;

| Name | Value |
|---- | -----|
| PIX_IN | &quot;PIX_IN&quot; |
| PIX_OUT | &quot;PIX_OUT&quot; |
| INTERNAL_TRANSFER_OUT | &quot;INTERNAL_TRANSFER_OUT&quot; |
| INTERNAL_TRANSFER_IN | &quot;INTERNAL_TRANSFER_IN&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



