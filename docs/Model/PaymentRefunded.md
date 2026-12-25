# PaymentRefunded

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Identificador da cobrança, no formato &#x60;P&#x60; + data e hora de Brasília (&#x60;AAAAMMDDhhmmss&#x60;) + 10 caracteres + &#x60;C&#x60; + número da conta. |
**method** | **string** | Meio de pagamento. |
**status** | **string** | &#x60;PENDING&#x60;: aguardando pagamento. &#x60;PAID&#x60;: paga. &#x60;REFUNDED&#x60;: estornada por inteiro. &#x60;EXPIRED&#x60;: venceu sem pagamento. |
**amount** | **int** | Valor cobrado. Em centavos. |
**description** | **string** | Texto exibido para quem paga. |
**service_fee** | **int** | Tarifa do recebimento, descontada do valor. Em centavos. |
**net_amount** | **int** | &#x60;amount − serviceFee&#x60;: o que é creditado na conta. Em centavos. |
**refunded_amount** | **int** | Quanto já voltou ao pagador, só estornos concluídos. Em centavos. |
**refund_fee** | **int** | Tarifa cobrada nos estornos concluídos. Em centavos. |
**refund_in_progress_amount** | **int** | Estorno pedido e ainda sem desfecho. Em centavos. |
**refundable_amount** | **int** | Quanto ainda pode ser estornado. &#x60;0&#x60; enquanto não pagou, enquanto há estorno em andamento e enquanto há contestação MED aberta. Em centavos. |
**open_infraction_protocol** | **string** | Protocolo da contestação MED aberta sobre a cobrança. &#x60;null&#x60; quando não há. |
**external_ref** | **string** | Sua referência, como enviada. |
**idempotency_key** | **string** | &#x60;Idempotency-Key&#x60; enviada na criação, como veio. &#x60;null&#x60; quando a criação não a enviou. |
**callback_url** | **string** | A &#x60;callbackUrl&#x60; enviada na criação, como foi aceita. &#x60;null&#x60; quando não houve. |
**created_at** | **\DateTime** | Data e hora em ISO 8601, UTC. |
**paid_at** | **\DateTime** | Quando foi paga. &#x60;null&#x60; até pagar. |
**refunded_at** | **\DateTime** | Quando foi estornada por inteiro. &#x60;null&#x60; até lá. |
**pix** | [**\PayZu\Hub\Model\PaymentPix**](PaymentPix.md) | Dados do QR Code. |
**customer** | [**\PayZu\Hub\Model\PaymentCustomer**](PaymentCustomer.md) | Pagador como informado na criação. |
**payer** | [**\PayZu\Hub\Model\PaymentPayer**](PaymentPayer.md) | Quem de fato pagou, como o banco informou. &#x60;null&#x60; até pagar. |
**refunds** | [**\PayZu\Hub\Model\RefundAttempt[]**](RefundAttempt.md) | Estornos da cobrança, do mais recente para o mais antigo. |
**refunded_breakdown** | [**\PayZu\Hub\Model\PaymentRefundedBreakdown**](PaymentRefundedBreakdown.md) | Decomposição de refundedAmount por causa. |
**expires_at** | **\DateTime** | Até quando o QR Code pode ser pago; nulo quando o banco não informa validade. |
**expired_at** | **\DateTime** | Data e hora em que a cobrança deixou de ser pagável (vencimento ou cancelamento). |
**canceled_at** | **\DateTime** | Data e hora do cancelamento da cobrança; nulo se não foi cancelada. |
**refund** | [**\PayZu\Hub\Model\RefundOutcome**](RefundOutcome.md) | Tentativa deste pedido: a que ele criou ou, na repetição com a mesma &#x60;Idempotency-Key&#x60;, a que a chave já tinha criado. É a mesma de &#x60;refunds&#x60;, com a chave junto. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
