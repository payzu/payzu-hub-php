# MerchantAccount

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Identificador da conta, o mesmo accountId dos avisos. |
**status** | **string** | Situação operacional da conta. |
**blocked_operations** | **string[]** | Operações recusadas enquanto houver bloqueio do banco parceiro. |
**held_by_staff** | **bool** | Indica se a PayZu retém a conta para análise. |
**holder** | [**\PayZu\Hub\Model\MerchantAccountHolder**](MerchantAccountHolder.md) | Titular da conta. |
**bank** | [**\PayZu\Hub\Model\MerchantAccountBank**](MerchantAccountBank.md) | Instituição onde a conta está aberta. |
**branch** | **string** | Agência da conta. |
**number** | **string** | Número da conta. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
