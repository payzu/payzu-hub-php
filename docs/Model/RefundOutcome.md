# RefundOutcome

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Identificador do estorno. É o &#x60;refundId&#x60; dos webhooks &#x60;REFUND_COMPLETED&#x60; e &#x60;REFUND_FAILED&#x60;. |
**status** | **string** | &#x60;PROCESSING&#x60;: valor reservado e devolução a caminho. &#x60;SETTLED&#x60;: devolvido ao pagador. &#x60;RELEASED&#x60;: recusado, com o valor de volta ao saldo. |
**amount** | **int** | Valor devolvido ao pagador. Em centavos. |
**service_fee** | **int** | Tarifa do estorno. Em centavos. |
**total_debited** | **int** | &#x60;amount + serviceFee&#x60;: o que sai da conta. Em centavos. |
**end_to_end_id** | **string** | End-to-end do Pix de devolução. &#x60;null&#x60; até concluir. |
**rejected_reason** | **string** | Mensagem fixa, para exibir, preenchida quando o banco recusou o estorno. |
**requested_at** | **\DateTime** | Quando o estorno foi pedido. ISO 8601, UTC. |
**settled_at** | **\DateTime** | Quando o estorno foi concluído. &#x60;null&#x60; até concluir. |
**released_at** | **\DateTime** | Quando o valor voltou ao saldo, após recusa. &#x60;null&#x60; se não houve recusa. |
**idempotency_key** | **string** | &#x60;Idempotency-Key&#x60; do pedido, como veio. &#x60;null&#x60; quando o pedido não a enviou. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
