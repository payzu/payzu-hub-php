# DecodedQrCode

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pix_key** | **string** | Chave Pix que o código carrega, inteira. &#x60;null&#x60; em código dinâmico. |
**url** | **string** | Endereço do payload, em código dinâmico. &#x60;null&#x60; no estático. |
**amount** | **int** | Valor fixado no código. &#x60;null&#x60; quando o pagador escolhe. Em centavos. |
**merchant_name** | **string** | Nome escrito por quem gerou o código. Não é verificado. |
**merchant_city** | **string** | Cidade escrita por quem gerou o código. Não é verificada. |
**txid** | **string** | Identificador que o recebedor pôs no código. |
**is_dynamic** | **bool** | &#x60;true&#x60; quando o código é de uso único. |
**is_amount_fixed** | **bool** | &#x60;true&#x60; quando &#x60;amount&#x60; não é &#x60;null&#x60;. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
