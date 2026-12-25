

# AccountLimits


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**payment** | [**OperationLimits**](OperationLimits.md) | Cobrança. |  |
|**withdraw** | [**OperationLimits**](OperationLimits.md) | Saque para chave. O mínimo e o máximo valem para toda saída por Pix. |  |
|**externalPayment** | [**OperationLimits**](OperationLimits.md) | Pagamento de QR Code: limites do saque, com tarifa própria. |  |
|**refund** | [**OperationLimits**](OperationLimits.md) | Estorno e devolução de depósito. O máximo por operação é o do saque; o mínimo não é conferido. |  |
|**internalTransfer** | [**OperationLimits**](OperationLimits.md) | Transferência entre contas PayZu. |  |
|**dailyWithdraw** | [**DailyLimit**](DailyLimit.md) | Teto diário das saídas por Pix. |  |
|**dailyInternalTransfer** | [**DailyLimit**](DailyLimit.md) | Teto diário das transferências entre contas. |  |
|**infraction** | [**AccountLimitsInfraction**](AccountLimitsInfraction.md) | Contestação MED. |  |



