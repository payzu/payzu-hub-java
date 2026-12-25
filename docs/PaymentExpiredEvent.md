

# PaymentExpiredEvent


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**paymentId** | **String** | Identificador da cobrança: o mesmo &#x60;id&#x60; que a API retorna. Aceito em &#x60;GET /transactions/payment/{paymentId}&#x60;. |  |
|**status** | [**StatusEnum**](#StatusEnum) |  |  |
|**amount** | **Long** | Valor cobrado, em centavos. |  |
|**metadata** | **Map&lt;String, Object&gt;** | O &#x60;metadata&#x60; enviado na criação. Só quando enviado e não vazio. |  [optional] |
|**externalRef** | **String** | A &#x60;externalRef&#x60; enviada na criação. Só quando enviada. |  [optional] |
|**expiredAt** | **OffsetDateTime** | Data e hora em que a cobrança expirou ou foi cancelada. |  |
|**canceledAt** | **OffsetDateTime** | Data e hora do cancelamento da cobrança; nulo se venceu pelo prazo. |  |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| EXPIRED | &quot;EXPIRED&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



