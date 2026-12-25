

# DepositRefunded


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** | Identificador do depósito. |  |
|**blockedAmount** | **Long** | Valor líquido retido por controle de depósito, em centavos. &#x60;0&#x60; sem retenção. Não inclui o bloqueio de MED. |  |
|**blockedAt** | **OffsetDateTime** | Quando a retenção foi registrada. &#x60;null&#x60; se não houve retenção. |  |
|**releasedAt** | **OffsetDateTime** | Quando a PayZu liberou a retenção. &#x60;null&#x60; se não houve liberação. |  |
|**method** | [**MethodEnum**](#MethodEnum) | Como o dinheiro entrou: &#x60;PIX&#x60; ou &#x60;TED&#x60; recebida. |  |
|**amount** | **Long** | Valor que o pagador mandou. Em centavos. |  |
|**serviceFee** | **Long** | Tarifa do recebimento. Em centavos. |  |
|**netAmount** | **Long** | &#x60;amount − serviceFee&#x60;: o que foi creditado. Em centavos. |  |
|**endToEndId** | **String** | End-to-end do Pix recebido. &#x60;null&#x60; quando &#x60;method&#x60; é &#x60;TED&#x60;, que não tem end-to-end. |  |
|**receiverPixKey** | **String** | Chave da sua conta que recebeu. |  |
|**payer** | [**PaymentPayer**](PaymentPayer.md) | Quem pagou, como o banco informou. |  |
|**paidAt** | **OffsetDateTime** | Quando o Pix caiu. |  |
|**createdAt** | **OffsetDateTime** | Data e hora em ISO 8601, UTC. |  |
|**refundedAmount** | **Long** | Quanto já foi devolvido, só devoluções concluídas. Em centavos. |  |
|**refundInProgressAmount** | **Long** | Devolução em andamento. Em centavos. |  |
|**refundableAmount** | **Long** | Quanto ainda pode ser devolvido, em centavos. &#x60;0&#x60; enquanto há retenção do depósito, devolução a caminho ou infração MED aberta. Sempre &#x60;0&#x60; quando &#x60;method&#x60; é &#x60;TED&#x60;, que não aceita devolução. |  |
|**openInfractionProtocol** | **String** | Protocolo da contestação MED aberta sobre o depósito. &#x60;null&#x60; quando não há. |  |
|**refunds** | [**List&lt;RefundAttempt&gt;**](RefundAttempt.md) | Devoluções do depósito, da mais recente para a mais antiga. |  |
|**withdrawId** | **String** | Identificador do saque de origem quando o depósito é devolução de um saque seu. |  |
|**refundedBreakdown** | [**DepositRefundedBreakdown**](DepositRefundedBreakdown.md) | Decomposição de refundedAmount por causa. |  |
|**refund** | [**RefundOutcome**](RefundOutcome.md) | Tentativa deste pedido: a que ele criou ou, na repetição com a mesma &#x60;Idempotency-Key&#x60;, a que a chave já tinha criado. É a mesma de &#x60;refunds&#x60;, com a chave junto. |  |



## Enum: MethodEnum

| Name | Value |
|---- | -----|
| PIX | &quot;PIX&quot; |
| TED | &quot;TED&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



