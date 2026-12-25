

# PaymentRefunded


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** | Identificador da cobrança, no formato &#x60;P&#x60; + data e hora de Brasília (&#x60;AAAAMMDDhhmmss&#x60;) + 10 caracteres + &#x60;C&#x60; + número da conta. |  |
|**method** | [**MethodEnum**](#MethodEnum) | Meio de pagamento. |  |
|**status** | [**StatusEnum**](#StatusEnum) | &#x60;PENDING&#x60;: aguardando pagamento. &#x60;PAID&#x60;: paga. &#x60;REFUNDED&#x60;: estornada por inteiro. &#x60;EXPIRED&#x60;: venceu sem pagamento. |  |
|**amount** | **Long** | Valor cobrado. Em centavos. |  |
|**description** | **String** | Texto exibido para quem paga. |  |
|**serviceFee** | **Long** | Tarifa do recebimento, descontada do valor. Em centavos. |  |
|**netAmount** | **Long** | &#x60;amount − serviceFee&#x60;: o que é creditado na conta. Em centavos. |  |
|**refundedAmount** | **Long** | Quanto já voltou ao pagador, só estornos concluídos. Em centavos. |  |
|**refundFee** | **Long** | Tarifa cobrada nos estornos concluídos. Em centavos. |  |
|**refundInProgressAmount** | **Long** | Estorno pedido e ainda sem desfecho. Em centavos. |  |
|**refundableAmount** | **Long** | Quanto ainda pode ser estornado. &#x60;0&#x60; enquanto não pagou, enquanto há estorno em andamento e enquanto há contestação MED aberta. Em centavos. |  |
|**openInfractionProtocol** | **String** | Protocolo da contestação MED aberta sobre a cobrança. &#x60;null&#x60; quando não há. |  |
|**externalRef** | **String** | Sua referência, como enviada. |  |
|**idempotencyKey** | **String** | &#x60;Idempotency-Key&#x60; enviada na criação, como veio. &#x60;null&#x60; quando a criação não a enviou. |  |
|**callbackUrl** | **String** | A &#x60;callbackUrl&#x60; enviada na criação, como foi aceita. &#x60;null&#x60; quando não houve. |  |
|**createdAt** | **OffsetDateTime** | Data e hora em ISO 8601, UTC. |  |
|**paidAt** | **OffsetDateTime** | Quando foi paga. &#x60;null&#x60; até pagar. |  |
|**refundedAt** | **OffsetDateTime** | Quando foi estornada por inteiro. &#x60;null&#x60; até lá. |  |
|**pix** | [**PaymentPix**](PaymentPix.md) | Dados do QR Code. |  |
|**customer** | [**PaymentCustomer**](PaymentCustomer.md) | Pagador como informado na criação. |  |
|**payer** | [**PaymentPayer**](PaymentPayer.md) | Quem de fato pagou, como o banco informou. &#x60;null&#x60; até pagar. |  |
|**refunds** | [**List&lt;RefundAttempt&gt;**](RefundAttempt.md) | Estornos da cobrança, do mais recente para o mais antigo. |  |
|**refundedBreakdown** | [**PaymentRefundedBreakdown**](PaymentRefundedBreakdown.md) | Decomposição de refundedAmount por causa. |  |
|**expiresAt** | **OffsetDateTime** | Até quando o QR Code pode ser pago; nulo quando o banco não informa validade. |  |
|**expiredAt** | **OffsetDateTime** | Data e hora em que a cobrança deixou de ser pagável (vencimento ou cancelamento). |  |
|**canceledAt** | **OffsetDateTime** | Data e hora do cancelamento da cobrança; nulo se não foi cancelada. |  |
|**refund** | [**RefundOutcome**](RefundOutcome.md) | Tentativa deste pedido: a que ele criou ou, na repetição com a mesma &#x60;Idempotency-Key&#x60;, a que a chave já tinha criado. É a mesma de &#x60;refunds&#x60;, com a chave junto. |  |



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



