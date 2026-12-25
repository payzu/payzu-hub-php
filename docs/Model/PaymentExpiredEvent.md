# PaymentExpiredEvent

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**payment_id** | **string** | Identificador da cobrança: o mesmo &#x60;id&#x60; que a API retorna. Aceito em &#x60;GET /transactions/payment/{paymentId}&#x60;. |
**status** | **string** |  |
**amount** | **int** | Valor cobrado, em centavos. |
**metadata** | **array<string,mixed>** | O &#x60;metadata&#x60; enviado na criação. Só quando enviado e não vazio. | [optional]
**external_ref** | **string** | A &#x60;externalRef&#x60; enviada na criação. Só quando enviada. | [optional]
**expired_at** | **\DateTime** | Data e hora em que a cobrança expirou ou foi cancelada. |
**canceled_at** | **\DateTime** | Data e hora do cancelamento da cobrança; nulo se venceu pelo prazo. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
