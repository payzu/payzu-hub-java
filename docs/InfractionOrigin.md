

# InfractionOrigin

Operação contestada.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**kind** | [**KindEnum**](#KindEnum) | &#x60;PAYMENT&#x60;: cobrança. &#x60;DEPOSIT&#x60;: Pix recebido sem cobrança. |  |
|**amount** | **Long** | Valor recebido. Em centavos. |  |
|**paidAt** | **OffsetDateTime** | Quando foi recebido. |  |
|**payerName** | **String** | Numa cobrança, o cliente informado; num depósito, o pagador informado pelo banco. |  |
|**payerDocument** | **String** | CPF mascarado ou CNPJ formatado. |  |
|**paymentId** | **String** | Identificador da cobrança contestada: o mesmo &#x60;id&#x60; que a API retorna e o &#x60;paymentId&#x60; dos avisos. &#x60;null&#x60; quando a origem é um depósito. |  |
|**depositId** | **String** | Identificador do depósito contestado, o mesmo do aviso &#x60;DEPOSIT_RECEIVED&#x60;. &#x60;null&#x60; quando a origem é uma cobrança. |  |



## Enum: KindEnum

| Name | Value |
|---- | -----|
| PAYMENT | &quot;PAYMENT&quot; |
| DEPOSIT | &quot;DEPOSIT&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



