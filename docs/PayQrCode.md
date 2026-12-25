

# PayQrCode


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**brCode** | **String** | Pix copia e cola, completo, como foi lido. |  |
|**amount** | **Long** | Valor a pagar. Obrigatório quando o código não fixa valor. Quando fixa, informe o valor conferido: diferente do valor do código na hora do pagamento é recusado, e o valor de um código dinâmico pode mudar depois da leitura. Em centavos. |  [optional] |
|**comment** | **String** | Texto enviado ao recebedor. Sem ele, vai o nome do recebedor que está no código. |  [optional] |
|**callbackUrl** | **String** | URL HTTPS pública que recebe todos os avisos desta operação, além dos endpoints cadastrados. Até 2048 caracteres. Exige o segredo de callback da conta. |  [optional] |
|**externalRef** | **String** | Sua referência para o pagamento, retornada na resposta, nas consultas e nos avisos &#x60;WITHDRAW_CREATED&#x60;, &#x60;WITHDRAW_COMPLETED&#x60; e &#x60;WITHDRAW_FAILED&#x60;. Não é única: repetir a referência em outro pedido cria outro pagamento. |  [optional] |
|**metadata** | **Map&lt;String, Object&gt;** | Objeto livre, retornado como veio na resposta, nas consultas e nos avisos &#x60;WITHDRAW_CREATED&#x60;, &#x60;WITHDRAW_COMPLETED&#x60; e &#x60;WITHDRAW_FAILED&#x60;. Até 20 chaves e 4 KB. |  [optional] |



