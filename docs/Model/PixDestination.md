# PixDestination

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source** | **string** | O que foi consultado: &#x60;PIX_KEY&#x60; ou &#x60;BR_CODE&#x60;. |
**pix_key** | **string** | Chave de destino. CPF, e-mail e telefone saem mascarados; CNPJ e chave aleatória, legíveis. |
**pix_key_type** | **string** | Tipo da chave, deduzido do formato. &#x60;null&#x60; quando o formato não é reconhecido. |
**holder** | [**\PayZu\Hub\Model\PixDestinationHolder**](PixDestinationHolder.md) | Titular da chave. &#x60;null&#x60; quando não há nome nem documento. |
**bank** | [**\PayZu\Hub\Model\WithdrawBank**](WithdrawBank.md) | Instituição de destino. &#x60;null&#x60; quando a consulta ao DICT não aconteceu ou não trouxe nada. |
**branch** | **string** | Agência de destino. &#x60;null&#x60; quando não informada. |
**account_number** | **string** | Conta de destino, com os quatro últimos dígitos visíveis. &#x60;null&#x60; quando não informada. |
**amount** | **int** | Valor fixado no código. Sempre &#x60;null&#x60; para chave. Em centavos. |
**is_amount_fixed** | **bool** | &#x60;true&#x60; quando &#x60;amount&#x60; não é &#x60;null&#x60;. |
**is_verified** | **bool** | &#x60;true&#x60; quando o nome veio do DICT; &#x60;false&#x60; quando veio do próprio QR Code. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
