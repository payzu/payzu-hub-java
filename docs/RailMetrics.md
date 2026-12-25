

# RailMetrics


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**method** | [**MethodEnum**](#MethodEnum) | Meio de pagamento. |  |
|**created** | **Long** | Cobranças criadas no período. |  |
|**paid** | **Long** | Cobranças do período que foram pagas, inclusive as estornadas depois. |  |
|**conversionRate** | **Long** | &#x60;paid / created&#x60;, em basis points. &#x60;null&#x60; sem cobranças. |  |
|**paidAmount** | **Long** | Soma bruta do que foi pago. Em centavos. |  |
|**feeAmount** | **Long** | Tarifa cobrada sobre as cobranças pagas, em centavos. A devolução depois não a devolve. |  |
|**netAmount** | **Long** | &#x60;paidAmount − feeAmount&#x60;: o que as cobranças pagas creditaram, em centavos. |  |
|**averageTicket** | **Long** | &#x60;paidAmount / paid&#x60;. &#x60;null&#x60; sem pagamentos. Em centavos. |  |
|**refundedAmount** | **Long** | Devolvido ao pagador, inclusive estorno parcial. Em centavos. |  |
|**refundRate** | **Long** | Proporção estornada, em basis points. &#x60;null&#x60; sem base. |  |
|**disputedAmount** | **Long** | Valor sob contestação MED. Em centavos. |  |
|**disputeRate** | **Long** | Proporção contestada, em basis points. &#x60;null&#x60; sem base. |  |
|**pending** | **Long** | Cobranças do período ainda não pagas. |  |
|**pendingAmount** | **Long** | Soma das cobranças não pagas. Em centavos. |  |
|**refunded** | **Long** | Cobranças com devolução, total ou parcial. |  |



## Enum: MethodEnum

| Name | Value |
|---- | -----|
| PIX | &quot;PIX&quot; |
| BOLETO | &quot;BOLETO&quot; |
| CREDITCARD | &quot;CREDITCARD&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



