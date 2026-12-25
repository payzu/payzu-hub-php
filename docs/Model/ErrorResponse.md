# ErrorResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | **string** | Descrição em português, pronta para exibir. Pode mudar sem aviso. |
**code** | **string** | Código estável do erro. É por ele que o seu sistema decide o que fazer. |
**details** | **array<string,mixed>** | Contexto estruturado do erro, quando existe. | [optional]
**request_id** | **string** | Identificador da requisição, o mesmo do cabeçalho X-Request-Id. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
