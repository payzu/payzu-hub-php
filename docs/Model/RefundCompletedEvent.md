# RefundCompletedEvent

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**refund_id** | **string** | Identificador da devolução: o &#x60;id&#x60; dentro de &#x60;refunds&#x60;, na cobrança ou no depósito. |
**payment_id** | **string** | Quando a devolução é de uma cobrança. | [optional]
**deposit_id** | **string** | Quando a devolução é de um depósito. Vem um dos dois. | [optional]
**status** | **string** |  |
**amount** | **int** | O que volta ao pagador, em centavos. |
**total_debited** | **int** | &#x60;amount&#x60; mais a tarifa de devolução, em centavos. |
**end_to_end_id** | **string** | End-to-end do Pix de devolução, quando o banco parceiro informa. | [optional]
**metadata** | **array<string,mixed>** | O &#x60;metadata&#x60; enviado na criação da cobrança. Só quando a devolução é de uma cobrança, e ele foi enviado e não está vazio. | [optional]
**settled_at** | **string** | Só no &#x60;REFUND_COMPLETED&#x60;: quando o estorno foi concluído (ISO 8601), o mesmo &#x60;settledAt&#x60; do item em &#x60;refunds[]&#x60;. | [optional]
**released_at** | **string** | Só no &#x60;REFUND_FAILED&#x60;: quando o valor voltou ao saldo (ISO 8601), o mesmo &#x60;releasedAt&#x60; do item em &#x60;refunds[]&#x60;. | [optional]
**external_ref** | **string** | A &#x60;externalRef&#x60; enviada na criação da cobrança. Só quando a devolução é de uma cobrança e ela foi enviada. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
