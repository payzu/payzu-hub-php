# InternalTransferReceivedEvent

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**transfer_id** | **string** | Identificador da transferência: o mesmo &#x60;id&#x60; que a API retorna, e o mesmo nas duas pontas. |
**status** | **string** |  |
**amount** | **int** | O que entrou, em centavos. |
**origin_account** | [**\PayZu\Hub\Model\InternalTransferSentEventDestinationAccount**](InternalTransferSentEventDestinationAccount.md) | Agência e número da conta que enviou. |
**confirmed_at** | **string** | Quando o dinheiro entrou (ISO 8601), o mesmo &#x60;confirmedAt&#x60; da consulta e do lado de quem pagou. Sempre vem em aviso novo; pode faltar no reenvio de um aviso anterior ao campo. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
