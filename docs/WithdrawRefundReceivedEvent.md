

# WithdrawRefundReceivedEvent


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**depositId** | **String** | Identificador do crédito da devolução. |  |
|**withdrawId** | **String** | Saque cujo Pix voltou, o mesmo &#x60;withdrawId&#x60; dos eventos de saque. |  |
|**amount** | **Long** | Valor devolvido, creditado sem tarifa, em centavos. |  |
|**originalAmount** | **Long** | O que o saque mandou ao destino, sem a tarifa, em centavos. |  |
|**partial** | **Boolean** | &#x60;true&#x60; quando voltou menos do que saiu. |  |
|**endToEndId** | **String** | End-to-end da devolução. |  |
|**originalEndToEndId** | **String** | End-to-end do Pix que saiu. |  |
|**returnedAt** | **OffsetDateTime** | Quando a devolução caiu na conta. |  |



