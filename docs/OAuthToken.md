

# OAuthToken


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**accessToken** | **String** | Token de acesso. Vai no header &#x60;Authorization: Bearer&#x60; das demais rotas. |  |
|**tokenType** | [**TokenTypeEnum**](#TokenTypeEnum) | Sempre &#x60;Bearer&#x60;. |  |
|**expiresIn** | **Long** | Validade do token, em segundos. |  |
|**scope** | **String** | Escopos da credencial, separados por espaço. |  |



## Enum: TokenTypeEnum

| Name | Value |
|---- | -----|
| BEARER | &quot;Bearer&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



