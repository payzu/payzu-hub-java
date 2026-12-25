

# CreatePixKey


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**type** | [**TypeEnum**](#TypeEnum) | Tipo da chave. O banco parceiro cria &#x60;EVP&#x60; e &#x60;CNPJ&#x60;; a de &#x60;CPF&#x60; depende do banco parceiro da conta. |  |
|**key** | **String** | Valor da chave. Obrigatório, exceto em &#x60;EVP&#x60;, em que não deve ser enviado. CPF e CNPJ precisam ser do titular da conta. |  [optional] |



## Enum: TypeEnum

| Name | Value |
|---- | -----|
| EVP | &quot;EVP&quot; |
| CNPJ | &quot;CNPJ&quot; |
| CPF | &quot;CPF&quot; |
| EMAIL | &quot;EMAIL&quot; |
| PHONE | &quot;PHONE&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



