

# Infraction


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**protocol** | **String** | Protocolo da contestação. É o identificador usado na consulta e nos webhooks. |  |
|**type** | [**TypeEnum**](#TypeEnum) | Motivo alegado. |  |
|**status** | [**StatusEnum**](#StatusEnum) | Etapa da contestação. &#x60;OPEN&#x60;, &#x60;CLOSED&#x60; e &#x60;CANCELLED&#x60; movem dinheiro; as demais são etapas entre os bancos. A cancelada devolve o valor bloqueado inteiro, sem taxa de análise. |  |
|**reportedBy** | [**ReportedByEnum**](#ReportedByEnum) | Ponta que abriu a contestação. |  |
|**reportDetails** | **String** | Relato de quem abriu. |  |
|**analysisResult** | [**AnalysisResultEnum**](#AnalysisResultEnum) | Desfecho, quando &#x60;CLOSED&#x60;. &#x60;AGREED&#x60;: procedente, o valor volta ao pagador. &#x60;DISAGREED&#x60;: improcedente, o valor fica com você. |  |
|**analysisDetails** | **String** | Justificativa do desfecho. |  |
|**endToEndId** | **String** | End-to-end do Pix contestado. |  |
|**blockedAmount** | **Long** | Valor separado do disponível enquanto a análise corre. Em centavos. |  |
|**feeCharged** | **Long** | Taxa de análise cobrada. &#x60;0&#x60; até o desfecho. Em centavos. |  |
|**settledAmount** | **Long** | Quanto voltou ao pagador. &#x60;0&#x60; até o desfecho. Em centavos. |  |
|**reportedAt** | **OffsetDateTime** | Quando foi aberta. |  |
|**dueAt** | **OffsetDateTime** | Prazo para responder. &#x60;null&#x60; quando não há. |  |
|**closedAt** | **OffsetDateTime** | Quando foi encerrada. |  |
|**origin** | [**InfractionOrigin**](InfractionOrigin.md) | Operação contestada. |  |



## Enum: TypeEnum

| Name | Value |
|---- | -----|
| REFUND_REQUEST | &quot;REFUND_REQUEST&quot; |
| FRAUD | &quot;FRAUD&quot; |
| REFUND_CANCELLED | &quot;REFUND_CANCELLED&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| OPEN | &quot;OPEN&quot; |
| ACKNOWLEDGED | &quot;ACKNOWLEDGED&quot; |
| DEFENDED | &quot;DEFENDED&quot; |
| ANSWERED | &quot;ANSWERED&quot; |
| WAITING_PSP | &quot;WAITING_PSP&quot; |
| WAITING_ADJUSTMENTS | &quot;WAITING_ADJUSTMENTS&quot; |
| CANCELLED | &quot;CANCELLED&quot; |
| CLOSED | &quot;CLOSED&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



## Enum: ReportedByEnum

| Name | Value |
|---- | -----|
| DEBITED_PARTICIPANT | &quot;DEBITED_PARTICIPANT&quot; |
| CREDITED_PARTICIPANT | &quot;CREDITED_PARTICIPANT&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



## Enum: AnalysisResultEnum

| Name | Value |
|---- | -----|
| AGREED | &quot;AGREED&quot; |
| DISAGREED | &quot;DISAGREED&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



