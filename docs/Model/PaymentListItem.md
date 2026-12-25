# PaymentListItem

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Identificador da cobrança. |
**method** | **string** | Meio de pagamento. |
**status** | **string** | Estado da cobrança. |
**amount** | **int** | Valor cobrado. Em centavos. |
**net_amount** | **int** | O que é creditado na conta, já sem a tarifa. Em centavos. |
**refunded_amount** | **int** | Quanto já voltou ao pagador, só estornos concluídos. Em centavos. |
**refund_in_progress_amount** | **int** | Estorno em andamento. Em centavos. |
**description** | **string** | Texto exibido para quem paga. |
**payer_name** | **string** | Nome do pagador informado na criação. |
**payer_document** | **string** | Documento do pagador informado na criação, só dígitos. |
**created_at** | **\DateTime** | Data e hora em ISO 8601, UTC. |
**paid_at** | **\DateTime** | Quando foi paga. &#x60;null&#x60; até pagar. |
**service_fee** | **int** | Tarifa do recebimento, em centavos. |
**refunded_at** | **\DateTime** | Data e hora da devolução total. |
**external_ref** | **string** | Sua referência, como enviada na criação. |
**end_to_end_id** | **string** | ID end-to-end do Pix que pagou. |
**expires_at** | **\DateTime** | Até quando o QR Code pode ser pago. |
**expired_at** | **\DateTime** | Data e hora em que deixou de ser pagável. |
**canceled_at** | **\DateTime** | Data e hora do cancelamento. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
