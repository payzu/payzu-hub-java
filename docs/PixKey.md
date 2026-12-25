

# PixKey


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** | Identificador da chave. É o que vai nas rotas de apagar e de definir a padrão. |  |
|**key** | **String** | Valor da chave, inteiro. |  |
|**type** | [**TypeEnum**](#TypeEnum) | Tipo da chave. |  |
|**isDefault** | **Boolean** | Se é a chave padrão da conta. |  |
|**createdAt** | **OffsetDateTime** | Data e hora em ISO 8601, UTC. |  |
|**updatedAt** | **OffsetDateTime** | Data e hora em ISO 8601, UTC. |  |
|**account** | [**PixKeyAccount**](PixKeyAccount.md) | Conta onde a chave foi criada. |  |



## Enum: TypeEnum

| Name | Value |
|---- | -----|
| EVP | &quot;EVP&quot; |
| CNPJ | &quot;CNPJ&quot; |
| CPF | &quot;CPF&quot; |
| EMAIL | &quot;EMAIL&quot; |
| PHONE | &quot;PHONE&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



