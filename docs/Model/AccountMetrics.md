# AccountMetrics

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**period** | [**\PayZu\Hub\Model\AccountMetricsPeriod**](AccountMetricsPeriod.md) | Período efetivamente usado. |
**rails** | [**\PayZu\Hub\Model\RailMetrics[]**](RailMetrics.md) | Um item por meio de pagamento da conta com números no período. |
**withdrawals** | [**\PayZu\Hub\Model\AccountMetricsWithdrawals**](AccountMetricsWithdrawals.md) | Saques do período que não falharam. |
**deposits** | [**\PayZu\Hub\Model\AccountMetricsWithdrawals**](AccountMetricsWithdrawals.md) | Pix recebidos sem cobrança, pela data em que caíram. |
**refunds** | [**\PayZu\Hub\Model\AccountMetricsWithdrawals**](AccountMetricsWithdrawals.md) | Devoluções concluídas no período, de cobrança e de depósito, pela data em que concluíram. |
**infractions** | [**\PayZu\Hub\Model\AccountMetricsWithdrawals**](AccountMetricsWithdrawals.md) | Infrações MED encerradas no período, pela data do desfecho. As canceladas não contam. |
**fees** | [**\PayZu\Hub\Model\AccountMetricsFees**](AccountMetricsFees.md) | Tarifas do período, somadas sobre todos os blocos. |
**pix_inflow** | [**\PayZu\Hub\Model\AccountMetricsWithdrawals**](AccountMetricsWithdrawals.md) | Tudo o que entrou por Pix: cobranças pagas e depósitos. &#x60;null&#x60; quando a conta não tem Pix. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
