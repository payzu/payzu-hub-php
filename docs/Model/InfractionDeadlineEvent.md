# InfractionDeadlineEvent

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**protocol** | **string** | Protocolo da infração. Aceito em &#x60;GET /transactions/infractions/{protocol}&#x60;. |
**payment_id** | **string** | Quando a infração é sobre uma cobrança. | [optional]
**deposit_id** | **string** | Quando a infração é sobre um depósito. Vem um dos dois. | [optional]
**amount** | **int** | Valor contestado, em centavos. |
**due_at** | **\DateTime** | Prazo de resposta. |
**hours_remaining** | **int** | &#x60;48&#x60;, &#x60;24&#x60; ou &#x60;6&#x60;: o marco do aviso. |
**metadata** | **array<string,mixed>** | O &#x60;metadata&#x60; enviado na criação da cobrança. Só quando a infração é sobre uma cobrança, e ele foi enviado e não está vazio. | [optional]
**external_ref** | **string** | A &#x60;externalRef&#x60; enviada na criação da cobrança. Só quando a infração é sobre uma cobrança e ela foi enviada. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
