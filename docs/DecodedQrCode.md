

# DecodedQrCode


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**pixKey** | **String** | Chave Pix que o código carrega, inteira. &#x60;null&#x60; em código dinâmico. |  |
|**url** | **String** | Endereço do payload, em código dinâmico. &#x60;null&#x60; no estático. |  |
|**amount** | **Long** | Valor fixado no código. &#x60;null&#x60; quando o pagador escolhe. Em centavos. |  |
|**merchantName** | **String** | Nome escrito por quem gerou o código. Não é verificado. |  |
|**merchantCity** | **String** | Cidade escrita por quem gerou o código. Não é verificada. |  |
|**txid** | **String** | Identificador que o recebedor pôs no código. |  |
|**isDynamic** | **Boolean** | &#x60;true&#x60; quando o código é de uso único. |  |
|**isAmountFixed** | **Boolean** | &#x60;true&#x60; quando &#x60;amount&#x60; não é &#x60;null&#x60;. |  |



