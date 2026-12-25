# InfractionOrigin

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | **string** | &#x60;PAYMENT&#x60;: cobrança. &#x60;DEPOSIT&#x60;: Pix recebido sem cobrança. |
**amount** | **int** | Valor recebido. Em centavos. |
**paid_at** | **\DateTime** | Quando foi recebido. |
**payer_name** | **string** | Numa cobrança, o cliente informado; num depósito, o pagador informado pelo banco. |
**payer_document** | **string** | CPF mascarado ou CNPJ formatado. |
**payment_id** | **string** | Identificador da cobrança contestada: o mesmo &#x60;id&#x60; que a API retorna e o &#x60;paymentId&#x60; dos avisos. &#x60;null&#x60; quando a origem é um depósito. |
**deposit_id** | **string** | Identificador do depósito contestado, o mesmo do aviso &#x60;DEPOSIT_RECEIVED&#x60;. &#x60;null&#x60; quando a origem é uma cobrança. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
