# WithdrawFailedEvent

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**withdraw_id** | **string** | Identificador do saque: o mesmo &#x60;id&#x60; que a API retorna. Aceito em &#x60;GET /transactions/withdraw/{withdrawId}&#x60;. |
**status** | **string** |  |
**operation** | **string** | &#x60;WITHDRAW&#x60; (saque para chave) ou &#x60;EXTERNAL_PAYMENT&#x60; (pagamento de copia e cola). |
**amount** | **int** | Valor pedido para o destino, em centavos. |
**service_fee** | **int** | Tarifa da operação, em centavos, somada por cima do &#x60;amount&#x60;. |
**total_debited** | **int** | &#x60;amount + serviceFee&#x60;: o que estava reservado e voltou ao saldo. |
**pix_key** | **string** | Chave de destino. No saque, a que você enviou; no pagamento de copia e cola, a do recebedor, mascarada quando é CPF, e-mail ou telefone. |
**reason** | **string** | Mensagem fixa, para exibir. |
**failure_code** | **string** | Só no &#x60;WITHDRAW_FAILED&#x60;: por que o saque falhou — &#x60;INVALID_DESTINATION&#x60;, &#x60;DESTINATION_REFUSED&#x60;, &#x60;LIMIT_EXCEEDED&#x60;, &#x60;TEMPORARY_FAILURE&#x60; ou &#x60;UNKNOWN&#x60;. O mesmo valor do &#x60;failureCode&#x60; da consulta. Num aviso anterior ao campo, reenviado depois, pode faltar: trate a ausência como &#x60;UNKNOWN&#x60;. | [optional]
**external_ref** | **string** | A &#x60;externalRef&#x60; enviada na criação. Só quando enviada. | [optional]
**metadata** | **array<string,mixed>** | O &#x60;metadata&#x60; enviado na criação. Só quando enviado e não vazio. | [optional]
**idempotency_key** | **string** | A &#x60;Idempotency-Key&#x60; do pedido. Só quando o pedido a trouxe. | [optional]
**confirmed_at** | **string** | Só no &#x60;WITHDRAW_COMPLETED&#x60;: quando o dinheiro chegou ao destino (ISO 8601), o mesmo &#x60;confirmedAt&#x60; da consulta. | [optional]
**failed_at** | **string** | Só no &#x60;WITHDRAW_FAILED&#x60;: quando o saque falhou e a reserva voltou ao saldo (ISO 8601), o mesmo &#x60;failedAt&#x60; da consulta. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
