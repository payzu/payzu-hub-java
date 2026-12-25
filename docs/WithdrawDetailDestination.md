

# WithdrawDetailDestination

Destino do saque.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**pixKey** | **String** | Chave de destino, mascarada: CPF, e-mail e telefone saem mascarados; CNPJ e chave aleatória, legíveis. |  |
|**pixKeyType** | [**PixKeyTypeEnum**](#PixKeyTypeEnum) | Tipo da chave, deduzido do formato. |  |
|**bank** | [**WithdrawBank**](WithdrawBank.md) | Instituição de destino. &#x60;null&#x60; quando não informada. |  |



## Enum: PixKeyTypeEnum

| Name | Value |
|---- | -----|
| EVP | &quot;EVP&quot; |
| CNPJ | &quot;CNPJ&quot; |
| CPF | &quot;CPF&quot; |
| EMAIL | &quot;EMAIL&quot; |
| PHONE | &quot;PHONE&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



