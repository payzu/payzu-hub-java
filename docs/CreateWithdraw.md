

# CreateWithdraw


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**amount** | **Long** | Valor que chega ao destino. A tarifa é somada por cima. Em centavos. |  |
|**pixKey** | **String** | Chave Pix de destino. |  |
|**pixKeyType** | [**PixKeyTypeEnum**](#PixKeyTypeEnum) | Tipo da chave. Conferido contra a chave; sem ele, o tipo é deduzido do formato, e 11 dígitos podem ser CPF ou celular. |  [optional] |
|**comment** | **String** | Texto enviado ao destinatário, quando o banco dele exibe. |  [optional] |
|**callbackUrl** | **String** | URL HTTPS pública que recebe todos os avisos desta operação, além dos endpoints cadastrados. Até 2048 caracteres. Exige o segredo de callback da conta. |  [optional] |
|**externalRef** | **String** | Sua referência para o saque, retornada na resposta, nas consultas e nos avisos &#x60;WITHDRAW_CREATED&#x60;, &#x60;WITHDRAW_COMPLETED&#x60; e &#x60;WITHDRAW_FAILED&#x60;. Não é única: repetir a referência em outro pedido cria outro saque. |  [optional] |
|**metadata** | **Map&lt;String, Object&gt;** | Objeto livre, retornado como veio na resposta, nas consultas e nos avisos &#x60;WITHDRAW_CREATED&#x60;, &#x60;WITHDRAW_COMPLETED&#x60; e &#x60;WITHDRAW_FAILED&#x60;. Até 20 chaves e 4 KB. |  [optional] |



## Enum: PixKeyTypeEnum

| Name | Value |
|---- | -----|
| EVP | &quot;EVP&quot; |
| CNPJ | &quot;CNPJ&quot; |
| CPF | &quot;CPF&quot; |
| EMAIL | &quot;EMAIL&quot; |
| PHONE | &quot;PHONE&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



