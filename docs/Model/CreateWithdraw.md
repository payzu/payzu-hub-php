# CreateWithdraw

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**amount** | **int** | Valor que chega ao destino. A tarifa é somada por cima. Em centavos. |
**pix_key** | **string** | Chave Pix de destino. |
**pix_key_type** | **string** | Tipo da chave. Conferido contra a chave; sem ele, o tipo é deduzido do formato, e 11 dígitos podem ser CPF ou celular. | [optional]
**comment** | **string** | Texto enviado ao destinatário, quando o banco dele exibe. | [optional]
**callback_url** | **string** | URL HTTPS pública que recebe todos os avisos desta operação, além dos endpoints cadastrados. Até 2048 caracteres. Exige o segredo de callback da conta. | [optional]
**external_ref** | **string** | Sua referência para o saque, retornada na resposta, nas consultas e nos avisos &#x60;WITHDRAW_CREATED&#x60;, &#x60;WITHDRAW_COMPLETED&#x60; e &#x60;WITHDRAW_FAILED&#x60;. Não é única: repetir a referência em outro pedido cria outro saque. | [optional]
**metadata** | **array<string,mixed>** | Objeto livre, retornado como veio na resposta, nas consultas e nos avisos &#x60;WITHDRAW_CREATED&#x60;, &#x60;WITHDRAW_COMPLETED&#x60; e &#x60;WITHDRAW_FAILED&#x60;. Até 20 chaves e 4 KB. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
