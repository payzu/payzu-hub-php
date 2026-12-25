# AccountBlockedEvent

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **string** |  |
**blocked_operations** | **string[]** | O que a API recusa enquanto o bloqueio vigora. &#x60;PIX_IN&#x60; vale para a cobrança, e &#x60;PIX_OUT&#x60; para o saque, o pagamento de copia e cola e a devolução. Um bloqueio que a PayZu não reconhece prende as quatro. |
**changed_at** | **\DateTime** | Quando a situação da conta mudou. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
