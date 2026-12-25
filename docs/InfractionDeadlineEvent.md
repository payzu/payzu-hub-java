

# InfractionDeadlineEvent


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**protocol** | **String** | Protocolo da infração. Aceito em &#x60;GET /transactions/infractions/{protocol}&#x60;. |  |
|**paymentId** | **String** | Quando a infração é sobre uma cobrança. |  [optional] |
|**depositId** | **String** | Quando a infração é sobre um depósito. Vem um dos dois. |  [optional] |
|**amount** | **Long** | Valor contestado, em centavos. |  |
|**dueAt** | **OffsetDateTime** | Prazo de resposta. |  |
|**hoursRemaining** | **Long** | &#x60;48&#x60;, &#x60;24&#x60; ou &#x60;6&#x60;: o marco do aviso. |  |
|**metadata** | **Map&lt;String, Object&gt;** | O &#x60;metadata&#x60; enviado na criação da cobrança. Só quando a infração é sobre uma cobrança, e ele foi enviado e não está vazio. |  [optional] |
|**externalRef** | **String** | A &#x60;externalRef&#x60; enviada na criação da cobrança. Só quando a infração é sobre uma cobrança e ela foi enviada. |  [optional] |



