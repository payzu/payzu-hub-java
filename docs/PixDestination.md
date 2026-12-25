

# PixDestination


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**source** | [**SourceEnum**](#SourceEnum) | O que foi consultado: &#x60;PIX_KEY&#x60; ou &#x60;BR_CODE&#x60;. |  |
|**pixKey** | **String** | Chave de destino. CPF, e-mail e telefone saem mascarados; CNPJ e chave aleatória, legíveis. |  |
|**pixKeyType** | [**PixKeyTypeEnum**](#PixKeyTypeEnum) | Tipo da chave, deduzido do formato. &#x60;null&#x60; quando o formato não é reconhecido. |  |
|**holder** | [**PixDestinationHolder**](PixDestinationHolder.md) | Titular da chave. &#x60;null&#x60; quando não há nome nem documento. |  |
|**bank** | [**WithdrawBank**](WithdrawBank.md) | Instituição de destino. &#x60;null&#x60; quando a consulta ao DICT não aconteceu ou não trouxe nada. |  |
|**branch** | **String** | Agência de destino. &#x60;null&#x60; quando não informada. |  |
|**accountNumber** | **String** | Conta de destino, com os quatro últimos dígitos visíveis. &#x60;null&#x60; quando não informada. |  |
|**amount** | **Long** | Valor fixado no código. Sempre &#x60;null&#x60; para chave. Em centavos. |  |
|**isAmountFixed** | **Boolean** | &#x60;true&#x60; quando &#x60;amount&#x60; não é &#x60;null&#x60;. |  |
|**isVerified** | **Boolean** | &#x60;true&#x60; quando o nome veio do DICT; &#x60;false&#x60; quando veio do próprio QR Code. |  |



## Enum: SourceEnum

| Name | Value |
|---- | -----|
| PIX_KEY | &quot;PIX_KEY&quot; |
| BR_CODE | &quot;BR_CODE&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



## Enum: PixKeyTypeEnum

| Name | Value |
|---- | -----|
| EVP | &quot;EVP&quot; |
| CNPJ | &quot;CNPJ&quot; |
| CPF | &quot;CPF&quot; |
| EMAIL | &quot;EMAIL&quot; |
| PHONE | &quot;PHONE&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



