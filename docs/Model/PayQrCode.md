# PayQrCode

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**br_code** | **string** | Pix copia e cola, completo, como foi lido. |
**amount** | **int** | Valor a pagar. Obrigatório quando o código não fixa valor. Quando fixa, informe o valor conferido: diferente do valor do código na hora do pagamento é recusado, e o valor de um código dinâmico pode mudar depois da leitura. Em centavos. | [optional]
**comment** | **string** | Texto enviado ao recebedor. Sem ele, vai o nome do recebedor que está no código. | [optional]
**callback_url** | **string** | URL HTTPS pública que recebe todos os avisos desta operação, além dos endpoints cadastrados. Até 2048 caracteres. Exige o segredo de callback da conta. | [optional]
**external_ref** | **string** | Sua referência para o pagamento, retornada na resposta, nas consultas e nos avisos &#x60;WITHDRAW_CREATED&#x60;, &#x60;WITHDRAW_COMPLETED&#x60; e &#x60;WITHDRAW_FAILED&#x60;. Não é única: repetir a referência em outro pedido cria outro pagamento. | [optional]
**metadata** | **array<string,mixed>** | Objeto livre, retornado como veio na resposta, nas consultas e nos avisos &#x60;WITHDRAW_CREATED&#x60;, &#x60;WITHDRAW_COMPLETED&#x60; e &#x60;WITHDRAW_FAILED&#x60;. Até 20 chaves e 4 KB. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
