# StatementEntryCounterparty

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** | Nome de quem pagou, nas entradas; de quem recebeu, nas saídas. Numa cobrança, o cliente que você informou. &#x60;null&#x60; quando não é conhecido. |
**document** | **string** | Documento dessa pessoa: inteiro na cobrança; mascarado no Pix recebido sem cobrança e nas saídas. &#x60;null&#x60; quando não é conhecido. |
**bank** | [**\PayZu\Hub\Model\WithdrawBank**](WithdrawBank.md) | Instituição da outra parte. &#x60;null&#x60; quando não informada. |
**pix_key** | **string** | Nas saídas por Pix, a chave de destino, mascarada. &#x60;null&#x60; nas entradas e na transferência entre contas. |
**account** | [**\PayZu\Hub\Model\InternalTransferSentEventDestinationAccount**](InternalTransferSentEventDestinationAccount.md) | Na transferência entre contas, a agência e o número da outra conta. &#x60;null&#x60; nas outras operações. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
