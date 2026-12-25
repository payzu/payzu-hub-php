# DepositRefunded

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Identificador do depósito. |
**blocked_amount** | **int** | Valor líquido retido por controle de depósito, em centavos. &#x60;0&#x60; sem retenção. Não inclui o bloqueio de MED. |
**blocked_at** | **\DateTime** | Quando a retenção foi registrada. &#x60;null&#x60; se não houve retenção. |
**released_at** | **\DateTime** | Quando a PayZu liberou a retenção. &#x60;null&#x60; se não houve liberação. |
**method** | **string** | Como o dinheiro entrou: &#x60;PIX&#x60; ou &#x60;TED&#x60; recebida. |
**amount** | **int** | Valor que o pagador mandou. Em centavos. |
**service_fee** | **int** | Tarifa do recebimento. Em centavos. |
**net_amount** | **int** | &#x60;amount − serviceFee&#x60;: o que foi creditado. Em centavos. |
**end_to_end_id** | **string** | End-to-end do Pix recebido. &#x60;null&#x60; quando &#x60;method&#x60; é &#x60;TED&#x60;, que não tem end-to-end. |
**receiver_pix_key** | **string** | Chave da sua conta que recebeu. |
**payer** | [**\PayZu\Hub\Model\PaymentPayer**](PaymentPayer.md) | Quem pagou, como o banco informou. |
**paid_at** | **\DateTime** | Quando o Pix caiu. |
**created_at** | **\DateTime** | Data e hora em ISO 8601, UTC. |
**refunded_amount** | **int** | Quanto já foi devolvido, só devoluções concluídas. Em centavos. |
**refund_in_progress_amount** | **int** | Devolução em andamento. Em centavos. |
**refundable_amount** | **int** | Quanto ainda pode ser devolvido, em centavos. &#x60;0&#x60; enquanto há retenção do depósito, devolução a caminho ou infração MED aberta. Sempre &#x60;0&#x60; quando &#x60;method&#x60; é &#x60;TED&#x60;, que não aceita devolução. |
**open_infraction_protocol** | **string** | Protocolo da contestação MED aberta sobre o depósito. &#x60;null&#x60; quando não há. |
**refunds** | [**\PayZu\Hub\Model\RefundAttempt[]**](RefundAttempt.md) | Devoluções do depósito, da mais recente para a mais antiga. |
**withdraw_id** | **string** | Identificador do saque de origem quando o depósito é devolução de um saque seu. |
**refunded_breakdown** | [**\PayZu\Hub\Model\DepositRefundedBreakdown**](DepositRefundedBreakdown.md) | Decomposição de refundedAmount por causa. |
**refund** | [**\PayZu\Hub\Model\RefundOutcome**](RefundOutcome.md) | Tentativa deste pedido: a que ele criou ou, na repetição com a mesma &#x60;Idempotency-Key&#x60;, a que a chave já tinha criado. É a mesma de &#x60;refunds&#x60;, com a chave junto. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
