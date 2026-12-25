# Balance

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total** | **int** | &#x60;available + blocked&#x60;. Em centavos. |
**available** | **int** | Saldo disponível para saque, pagamento de QR Code e estorno. É o total das linhas do extrato. Em centavos. |
**blocked** | **int** | Saldo na conta que não pode ser usado: a soma dos três campos abaixo. Em centavos. |
**blocked_by_security** | **int** | Preso por contestação MED em andamento e por outros bloqueios que não são de saque nem de estorno, como a reserva de uma transferência sem desfecho. Em centavos. |
**blocked_by_withdraw** | **int** | Preso por saque em andamento. Em centavos. |
**blocked_by_refund** | **int** | Preso por estorno em andamento. Em centavos. |
**synced_at** | **\DateTime** | Instante da resposta. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
