

# InternalTransferReceivedEvent


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**transferId** | **String** | Identificador da transferência: o mesmo &#x60;id&#x60; que a API retorna, e o mesmo nas duas pontas. |  |
|**status** | [**StatusEnum**](#StatusEnum) |  |  |
|**amount** | **Long** | O que entrou, em centavos. |  |
|**originAccount** | [**InternalTransferSentEventDestinationAccount**](InternalTransferSentEventDestinationAccount.md) | Agência e número da conta que enviou. |  |
|**confirmedAt** | **String** | Quando o dinheiro entrou (ISO 8601), o mesmo &#x60;confirmedAt&#x60; da consulta e do lado de quem pagou. Sempre vem em aviso novo; pode faltar no reenvio de um aviso anterior ao campo. |  [optional] |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| CONFIRMED | &quot;CONFIRMED&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



