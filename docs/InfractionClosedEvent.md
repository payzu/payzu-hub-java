

# InfractionClosedEvent


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**protocol** | **String** | Protocolo da infração. Aceito em &#x60;GET /transactions/infractions/{protocol}&#x60;. |  |
|**status** | [**StatusEnum**](#StatusEnum) | &#x60;CLOSED&#x60; quando foi encerrada; &#x60;CANCELLED&#x60; quando foi cancelada. |  |
|**paymentId** | **String** | Quando a infração é sobre uma cobrança. |  [optional] |
|**depositId** | **String** | Quando a infração é sobre um depósito. Vem um dos dois. |  [optional] |
|**amount** | **Long** | Valor da cobrança ou do depósito contestado, em centavos. |  |
|**reportDetails** | **String** | Relato de quem contestou. |  |
|**analysisResult** | [**AnalysisResultEnum**](#AnalysisResultEnum) | &#x60;AGREED&#x60; (procedente) ou &#x60;DISAGREED&#x60; (improcedente), quando há. |  [optional] |
|**dueAt** | **OffsetDateTime** | Prazo de resposta, quando há. |  [optional] |
|**blockedAmount** | **Long** | O que foi separado do saldo, em centavos. Só quando maior que zero. |  [optional] |
|**settledAmount** | **Long** | O que voltou ao pagador, em centavos. Pode ser &#x60;0&#x60;. |  |
|**feeCharged** | **Long** | Taxa de análise cobrada, em centavos. Pode ser &#x60;0&#x60;. |  |
|**metadata** | **Map&lt;String, Object&gt;** | O &#x60;metadata&#x60; enviado na criação da cobrança. Só quando a infração é sobre uma cobrança, e ele foi enviado e não está vazio. |  [optional] |
|**closedAt** | **String** | Só no &#x60;INFRACTION_CLOSED&#x60; com &#x60;status&#x60; &#x60;CLOSED&#x60;: quando a contestação foi encerrada (ISO 8601), o mesmo &#x60;closedAt&#x60; da consulta. Some no &#x60;CANCELLED&#x60;. |  [optional] |
|**externalRef** | **String** | A &#x60;externalRef&#x60; enviada na criação da cobrança. Só quando a infração é sobre uma cobrança e ela foi enviada. |  [optional] |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| CLOSED | &quot;CLOSED&quot; |
| CANCELLED | &quot;CANCELLED&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



## Enum: AnalysisResultEnum

| Name | Value |
|---- | -----|
| AGREED | &quot;AGREED&quot; |
| DISAGREED | &quot;DISAGREED&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



