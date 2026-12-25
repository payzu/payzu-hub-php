# InternalTransferSentEvent

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**transfer_id** | **string** | Identificador da transferência: o mesmo &#x60;id&#x60; que a API retorna, e o mesmo nas duas pontas. |
**status** | **string** |  |
**amount** | **int** | O que foi para o destino, em centavos. |
**service_fee** | **int** | Tarifa, em centavos. |
**total_debited** | **int** | &#x60;amount + serviceFee&#x60;: o que saiu da conta. |
**destination_account** | [**\PayZu\Hub\Model\InternalTransferSentEventDestinationAccount**](InternalTransferSentEventDestinationAccount.md) | Agência e número da conta que recebeu. |
**external_ref** | **string** | A &#x60;externalRef&#x60; enviada na criação. Só quando enviada. | [optional]
**metadata** | **array<string,mixed>** | O &#x60;metadata&#x60; enviado na criação. Só quando enviado e não vazio. | [optional]
**idempotency_key** | **string** | A &#x60;Idempotency-Key&#x60; do pedido. Só quando o pedido a trouxe. | [optional]
**confirmed_at** | **string** | Quando o dinheiro chegou ao destino (ISO 8601), o mesmo &#x60;confirmedAt&#x60; da consulta. Sempre vem em aviso novo; pode faltar no reenvio de um aviso anterior ao campo. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
