

# OAuthTokenRequest


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**grantType** | [**GrantTypeEnum**](#GrantTypeEnum) | Sempre &#x60;client_credentials&#x60;. |  |
|**clientId** | **String** | &#x60;client_id&#x60; da credencial. Alternativa ao header &#x60;Authorization: Basic&#x60;; o header tem precedência. |  [optional] |
|**clientSecret** | **String** | &#x60;client_secret&#x60; da credencial. Alternativa ao header &#x60;Authorization: Basic&#x60;. |  [optional] |



## Enum: GrantTypeEnum

| Name | Value |
|---- | -----|
| CLIENT_CREDENTIALS | &quot;client_credentials&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



