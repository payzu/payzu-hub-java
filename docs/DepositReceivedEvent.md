

# DepositReceivedEvent


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**depositId** | **String** | Identificador do depósito. Aceito em &#x60;GET /transactions/deposit/{depositId}&#x60;. |  |
|**amount** | **Long** | Valor recebido, em centavos. |  |
|**serviceFee** | **Long** | Tarifa do recebimento, em centavos. |  |
|**netAmount** | **Long** | &#x60;amount − serviceFee&#x60;: o que foi creditado. |  |
|**blockedAmount** | **Long** | Quanto do &#x60;netAmount&#x60; entrou retido, em centavos. &#x60;0&#x60; quando o depósito entrou livre; igual ao &#x60;netAmount&#x60; quando o recebimento de depósitos está desabilitado na conta. Enquanto retido, o valor não paga saque, pagamento nem devolução. |  |
|**method** | [**MethodEnum**](#MethodEnum) | Como o dinheiro entrou: &#x60;PIX&#x60; ou &#x60;TED&#x60; recebida. |  |
|**endToEndId** | **String** | End-to-end do Pix recebido. &#x60;null&#x60; quando &#x60;method&#x60; é &#x60;TED&#x60;, que não tem end-to-end. |  |
|**payerName** | **String** | Nome do pagador, quando o banco parceiro informa. |  [optional] |
|**payerDocument** | **String** | CPF ou CNPJ do pagador, inteiro, como o banco parceiro informou. Só quando informado. |  [optional] |
|**paidAt** | **String** | Quando o PIX caiu (ISO 8601): a hora que o banco parceiro informou ou, sem ela, a hora em que recebemos o aviso dele. O mesmo &#x60;paidAt&#x60; da consulta. Sempre vem em aviso novo; pode faltar no reenvio de um aviso anterior ao campo. |  [optional] |
|**receiverPixKey** | **String** | A chave da sua conta que recebeu o PIX, a mesma da consulta. Só quando o banco parceiro informa. |  [optional] |



## Enum: MethodEnum

| Name | Value |
|---- | -----|
| PIX | &quot;PIX&quot; |
| TED | &quot;TED&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



