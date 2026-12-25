# InternalTransferCounterparty

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** | Nome da outra conta: o nome fantasia, ou a razão social quando não há. |
**document** | **string** | Documento da outra conta: CPF mascarado ou CNPJ formatado. Vazio quando não é conhecido. |
**bank** | [**\PayZu\Hub\Model\WithdrawBank**](WithdrawBank.md) | Instituição da outra conta. &#x60;null&#x60; quando não informada. |
**account** | [**\PayZu\Hub\Model\InternalTransferSentEventDestinationAccount**](InternalTransferSentEventDestinationAccount.md) | Agência e número da outra conta: a de destino, se você enviou; a de origem, se você recebeu. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
