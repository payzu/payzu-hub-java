

# PixDestinationRequest


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**pixKey** | **String** | Chave Pix a consultar. Envie &#x60;pixKey&#x60; ou &#x60;brCode&#x60;, nunca os dois. |  [optional] |
|**pixKeyType** | [**PixKeyTypeEnum**](#PixKeyTypeEnum) | Tipo da chave. Só com &#x60;pixKey&#x60;. |  [optional] |
|**brCode** | **String** | Pix copia e cola a consultar. |  [optional] |



## Enum: PixKeyTypeEnum

| Name | Value |
|---- | -----|
| EVP | &quot;EVP&quot; |
| CNPJ | &quot;CNPJ&quot; |
| CPF | &quot;CPF&quot; |
| EMAIL | &quot;EMAIL&quot; |
| PHONE | &quot;PHONE&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



