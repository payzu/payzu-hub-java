

# PaymentCreatedEvent


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**paymentId** | **String** | Identificador da cobrança: o mesmo &#x60;id&#x60; que a API retorna. Aceito em &#x60;GET /transactions/payment/{paymentId}&#x60;. |  |
|**status** | [**StatusEnum**](#StatusEnum) |  |  |
|**amount** | **Long** | Valor cobrado, em centavos. |  |
|**method** | [**MethodEnum**](#MethodEnum) | Meio de pagamento. |  |
|**createdAt** | **OffsetDateTime** | Data de criação, ISO 8601. |  |
|**qrCode** | **String** | Pix copia e cola, quando o banco parceiro informa. |  [optional] |
|**metadata** | **Map&lt;String, Object&gt;** | O &#x60;metadata&#x60; enviado na criação. Só quando enviado e não vazio. |  [optional] |
|**externalRef** | **String** | A &#x60;externalRef&#x60; enviada na criação. Só quando enviada. |  [optional] |
|**expiresAt** | **OffsetDateTime** | Até quando o QR Code pode ser pago. |  |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| PENDING | &quot;PENDING&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



## Enum: MethodEnum

| Name | Value |
|---- | -----|
| PIX | &quot;PIX&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



