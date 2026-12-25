

# ErrorResponse


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**message** | **String** | Descrição em português, pronta para exibir. Pode mudar sem aviso. |  |
|**code** | **String** | Código estável do erro. É por ele que o seu sistema decide o que fazer. |  |
|**details** | **Map&lt;String, Object&gt;** | Contexto estruturado do erro, quando existe. |  [optional] |
|**requestId** | **String** | Identificador da requisição, o mesmo do cabeçalho X-Request-Id. |  |



