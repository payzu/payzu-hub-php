# WithdrawRefundReceivedEvent

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**deposit_id** | **string** | Identificador do crédito da devolução. |
**withdraw_id** | **string** | Saque cujo Pix voltou, o mesmo &#x60;withdrawId&#x60; dos eventos de saque. |
**amount** | **int** | Valor devolvido, creditado sem tarifa, em centavos. |
**original_amount** | **int** | O que o saque mandou ao destino, sem a tarifa, em centavos. |
**partial** | **bool** | &#x60;true&#x60; quando voltou menos do que saiu. |
**end_to_end_id** | **string** | End-to-end da devolução. |
**original_end_to_end_id** | **string** | End-to-end do Pix que saiu. |
**returned_at** | **\DateTime** | Quando a devolução caiu na conta. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
