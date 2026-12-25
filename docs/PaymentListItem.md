

# PaymentListItem


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** | Identificador da cobrança. |  |
|**method** | [**MethodEnum**](#MethodEnum) | Meio de pagamento. |  |
|**status** | [**StatusEnum**](#StatusEnum) | Estado da cobrança. |  |
|**amount** | **Long** | Valor cobrado. Em centavos. |  |
|**netAmount** | **Long** | O que é creditado na conta, já sem a tarifa. Em centavos. |  |
|**refundedAmount** | **Long** | Quanto já voltou ao pagador, só estornos concluídos. Em centavos. |  |
|**refundInProgressAmount** | **Long** | Estorno em andamento. Em centavos. |  |
|**description** | **String** | Texto exibido para quem paga. |  |
|**payerName** | **String** | Nome do pagador informado na criação. |  |
|**payerDocument** | **String** | Documento do pagador informado na criação, só dígitos. |  |
|**createdAt** | **OffsetDateTime** | Data e hora em ISO 8601, UTC. |  |
|**paidAt** | **OffsetDateTime** | Quando foi paga. &#x60;null&#x60; até pagar. |  |
|**serviceFee** | **Long** | Tarifa do recebimento, em centavos. |  |
|**refundedAt** | **OffsetDateTime** | Data e hora da devolução total. |  |
|**externalRef** | **String** | Sua referência, como enviada na criação. |  |
|**endToEndId** | **String** | ID end-to-end do Pix que pagou. |  |
|**expiresAt** | **OffsetDateTime** | Até quando o QR Code pode ser pago. |  |
|**expiredAt** | **OffsetDateTime** | Data e hora em que deixou de ser pagável. |  |
|**canceledAt** | **OffsetDateTime** | Data e hora do cancelamento. |  |



## Enum: MethodEnum

| Name | Value |
|---- | -----|
| PIX | &quot;PIX&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| PENDING | &quot;PENDING&quot; |
| PAID | &quot;PAID&quot; |
| REFUNDED | &quot;REFUNDED&quot; |
| EXPIRED | &quot;EXPIRED&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



