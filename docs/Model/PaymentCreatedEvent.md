# PaymentCreatedEvent

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**payment_id** | **string** | Identificador da cobrança: o mesmo &#x60;id&#x60; que a API retorna. Aceito em &#x60;GET /transactions/payment/{paymentId}&#x60;. |
**status** | **string** |  |
**amount** | **int** | Valor cobrado, em centavos. |
**method** | **string** | Meio de pagamento. |
**created_at** | **\DateTime** | Data de criação, ISO 8601. |
**qr_code** | **string** | Pix copia e cola, quando o banco parceiro informa. | [optional]
**metadata** | **array<string,mixed>** | O &#x60;metadata&#x60; enviado na criação. Só quando enviado e não vazio. | [optional]
**external_ref** | **string** | A &#x60;externalRef&#x60; enviada na criação. Só quando enviada. | [optional]
**expires_at** | **\DateTime** | Até quando o QR Code pode ser pago. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
