

# Balance


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**total** | **Long** | &#x60;available + blocked&#x60;. Em centavos. |  |
|**available** | **Long** | Saldo disponível para saque, pagamento de QR Code e estorno. É o total das linhas do extrato. Em centavos. |  |
|**blocked** | **Long** | Saldo na conta que não pode ser usado: a soma dos três campos abaixo. Em centavos. |  |
|**blockedBySecurity** | **Long** | Preso por contestação MED em andamento e por outros bloqueios que não são de saque nem de estorno, como a reserva de uma transferência sem desfecho. Em centavos. |  |
|**blockedByWithdraw** | **Long** | Preso por saque em andamento. Em centavos. |  |
|**blockedByRefund** | **Long** | Preso por estorno em andamento. Em centavos. |  |
|**syncedAt** | **OffsetDateTime** | Instante da resposta. |  |



