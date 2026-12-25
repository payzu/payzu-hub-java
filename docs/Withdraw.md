

# Withdraw


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** | Identificador do saque, no formato &#x60;P&#x60; + data e hora de Brasília (&#x60;AAAAMMDDhhmmss&#x60;) + 10 caracteres + &#x60;C&#x60; + número da conta. |  |
|**status** | [**StatusEnum**](#StatusEnum) | &#x60;PROCESSING&#x60;: a caminho, com o valor reservado. &#x60;CONFIRMED&#x60;: dinheiro entregue. &#x60;FAILED&#x60;: não saiu, e a reserva voltou ao saldo. |  |
|**amount** | **Long** | Valor que chega ao destino. Em centavos. |  |
|**serviceFee** | **Long** | Tarifa, somada por cima. Em centavos. |  |
|**totalDebited** | **Long** | &#x60;amount + serviceFee&#x60;: o que sai da conta. Em centavos. |  |
|**pixKey** | **String** | Chave de destino. No saque, a chave enviada, normalizada; no pagamento de QR Code, mascarada (CPF, e-mail e telefone saem mascarados; CNPJ e chave aleatória, legíveis.) |  |
|**bank** | [**WithdrawBank**](WithdrawBank.md) | Instituição de destino. &#x60;null&#x60; quando não informada. |  |
|**comment** | **String** | Texto enviado ao destinatário. |  |
|**endToEndId** | **String** | End-to-end do Pix. &#x60;null&#x60; até o banco registrar. |  |
|**failureReason** | **String** | Mensagem fixa, para exibir, quando a operação foi recusada. Não traz o motivo detalhado. &#x60;null&#x60; quando não houve recusa. |  |
|**callbackUrl** | **String** | A &#x60;callbackUrl&#x60; enviada na criação, como foi aceita. &#x60;null&#x60; quando não houve. |  |
|**createdAt** | **OffsetDateTime** | Data e hora em ISO 8601, UTC. |  |
|**confirmedAt** | **OffsetDateTime** | Quando o dinheiro chegou ao destino. |  |
|**externalRef** | **String** | A &#x60;externalRef&#x60; enviada na criação. &#x60;null&#x60; quando não houve. |  |
|**metadata** | **Map&lt;String, Object&gt;** | O &#x60;metadata&#x60; enviado na criação, como veio. &#x60;null&#x60; quando não houve ou veio vazio. |  |
|**idempotencyKey** | **String** | A &#x60;Idempotency-Key&#x60; do pedido. &#x60;null&#x60; quando o pedido não a trouxe. |  |
|**failureCode** | [**FailureCodeEnum**](#FailureCodeEnum) | Categoria da falha do saque ou pagamento de QR Code; nulo quando não falhou. |  |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| PROCESSING | &quot;PROCESSING&quot; |
| CONFIRMED | &quot;CONFIRMED&quot; |
| FAILED | &quot;FAILED&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



## Enum: FailureCodeEnum

| Name | Value |
|---- | -----|
| INVALID_DESTINATION | &quot;INVALID_DESTINATION&quot; |
| DESTINATION_REFUSED | &quot;DESTINATION_REFUSED&quot; |
| LIMIT_EXCEEDED | &quot;LIMIT_EXCEEDED&quot; |
| TEMPORARY_FAILURE | &quot;TEMPORARY_FAILURE&quot; |
| UNKNOWN | &quot;UNKNOWN&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



