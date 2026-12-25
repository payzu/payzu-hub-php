# StatementEntry

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Identificador da linha. Serve só como cursor da paginação. |
**amount** | **int** | Valor com sinal: positivo entrou, negativo saiu. Em centavos. |
**balance_after** | **int** | Saldo disponível depois da linha. Em centavos. |
**description** | **string** | Rótulo curto, para exibir. É o texto de quando a linha foi registrada, e não muda depois; o estado atual está em &#x60;status&#x60;. |
**end_to_end_id** | **string** | Identificador end-to-end do Pix de origem, inclusive em devolução e MED. &#x60;null&#x60; quando não se aplica. |
**infraction_protocol** | **string** | Protocolo da contestação, nas linhas de MED. |
**gross** | **int** | Valor cheio da operação. No recebimento, o que o pagador pagou; no saque, o que chegou ao destino. Em centavos. |
**fee** | **int** | Tarifa da operação. Em centavos. |
**status** | **string** | Estado atual da operação, em saque, devolução e transferência: &#x60;PROCESSING&#x60; em andamento, &#x60;SETTLED&#x60; concluída, &#x60;RETURNED&#x60; recusada com o valor de volta. &#x60;null&#x60; nas demais. |
**status_reason** | **string** | Mensagem fixa, para exibir, quando o banco parceiro recusou aprovar o saque e o valor segue reservado. &#x60;null&#x60; nas outras linhas. |
**status_at** | **\DateTime** | Quando a operação concluiu ou voltou. |
**payout_operation** | **string** | Nas linhas de saque: &#x60;WITHDRAW&#x60; (saque para chave) ou &#x60;EXTERNAL_PAYMENT&#x60; (pagamento de QR Code). |
**counterparty** | [**\PayZu\Hub\Model\StatementEntryCounterparty**](StatementEntryCounterparty.md) | Com quem foi a operação. &#x60;null&#x60; onde não há outra parte, como nas linhas de infração MED. |
**posted_at** | **\DateTime** | Quando o dinheiro se moveu. |
**failure_code** | **string** | Categoria da falha do saque ou pagamento de QR Code; nulo quando não falhou. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
