# AccountLimits

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**payment** | [**\PayZu\Hub\Model\OperationLimits**](OperationLimits.md) | Cobrança. |
**withdraw** | [**\PayZu\Hub\Model\OperationLimits**](OperationLimits.md) | Saque para chave. O mínimo e o máximo valem para toda saída por Pix. |
**external_payment** | [**\PayZu\Hub\Model\OperationLimits**](OperationLimits.md) | Pagamento de QR Code: limites do saque, com tarifa própria. |
**refund** | [**\PayZu\Hub\Model\OperationLimits**](OperationLimits.md) | Estorno e devolução de depósito. O máximo por operação é o do saque; o mínimo não é conferido. |
**internal_transfer** | [**\PayZu\Hub\Model\OperationLimits**](OperationLimits.md) | Transferência entre contas PayZu. |
**daily_withdraw** | [**\PayZu\Hub\Model\DailyLimit**](DailyLimit.md) | Teto diário das saídas por Pix. |
**daily_internal_transfer** | [**\PayZu\Hub\Model\DailyLimit**](DailyLimit.md) | Teto diário das transferências entre contas. |
**infraction** | [**\PayZu\Hub\Model\AccountLimitsInfraction**](AccountLimitsInfraction.md) | Contestação MED. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
