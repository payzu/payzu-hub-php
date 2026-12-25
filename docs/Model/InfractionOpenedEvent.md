# InfractionOpenedEvent

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**protocol** | **string** | Protocolo da infração. Aceito em &#x60;GET /transactions/infractions/{protocol}&#x60;. |
**status** | **string** |  |
**payment_id** | **string** | Quando a infração é sobre uma cobrança. | [optional]
**deposit_id** | **string** | Quando a infração é sobre um depósito. Vem um dos dois. | [optional]
**amount** | **int** | Valor da cobrança ou do depósito contestado, em centavos. |
**report_details** | **string** | Relato de quem contestou. |
**due_at** | **\DateTime** | Prazo de resposta, quando há. | [optional]
**blocked_amount** | **int** | O que foi separado do saldo, em centavos. Só quando maior que zero. | [optional]
**metadata** | **array<string,mixed>** | O &#x60;metadata&#x60; enviado na criação da cobrança. Só quando a infração é sobre uma cobrança, e ele foi enviado e não está vazio. | [optional]
**closed_at** | **string** | Só no &#x60;INFRACTION_CLOSED&#x60; com &#x60;status&#x60; &#x60;CLOSED&#x60;: quando a contestação foi encerrada (ISO 8601), o mesmo &#x60;closedAt&#x60; da consulta. Some no &#x60;CANCELLED&#x60;. | [optional]
**external_ref** | **string** | A &#x60;externalRef&#x60; enviada na criação da cobrança. Só quando a infração é sobre uma cobrança e ela foi enviada. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
