# RailMetrics

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**method** | **string** | Meio de pagamento. |
**created** | **int** | Cobranças criadas no período. |
**paid** | **int** | Cobranças do período que foram pagas, inclusive as estornadas depois. |
**conversion_rate** | **int** | &#x60;paid / created&#x60;, em basis points. &#x60;null&#x60; sem cobranças. |
**paid_amount** | **int** | Soma bruta do que foi pago. Em centavos. |
**fee_amount** | **int** | Tarifa cobrada sobre as cobranças pagas, em centavos. A devolução depois não a devolve. |
**net_amount** | **int** | &#x60;paidAmount − feeAmount&#x60;: o que as cobranças pagas creditaram, em centavos. |
**average_ticket** | **int** | &#x60;paidAmount / paid&#x60;. &#x60;null&#x60; sem pagamentos. Em centavos. |
**refunded_amount** | **int** | Devolvido ao pagador, inclusive estorno parcial. Em centavos. |
**refund_rate** | **int** | Proporção estornada, em basis points. &#x60;null&#x60; sem base. |
**disputed_amount** | **int** | Valor sob contestação MED. Em centavos. |
**dispute_rate** | **int** | Proporção contestada, em basis points. &#x60;null&#x60; sem base. |
**pending** | **int** | Cobranças do período ainda não pagas. |
**pending_amount** | **int** | Soma das cobranças não pagas. Em centavos. |
**refunded** | **int** | Cobranças com devolução, total ou parcial. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
