# WebhookDeliveryDetail

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Identificador da entrega. É o &#x60;X-Payzu-Delivery&#x60; e o &#x60;id&#x60; do corpo do aviso. |
**event** | **string** | Evento avisado. |
**status** | **string** | &#x60;PENDING&#x60;: ainda não foi tentada. &#x60;DELIVERED&#x60;: o seu endpoint respondeu &#x60;2xx&#x60;. &#x60;FAILED&#x60;: falhou e será tentada de novo. &#x60;ABANDONED&#x60;: a fila desistiu depois de 10 tentativas. |
**attempts** | **int** | Tentativas feitas até agora, contando os reenvios. |
**response_code** | **int** | Status HTTP que o seu endpoint devolveu na última tentativa. &#x60;null&#x60; quando ele não chegou a responder. |
**webhook_id** | **string** | Webhook cadastrado que recebeu o aviso. &#x60;null&#x60; quando a entrega foi para a &#x60;callbackUrl&#x60; da operação. |
**webhook_url** | **string** | Para onde o aviso foi: a URL do webhook ou a &#x60;callbackUrl&#x60; da operação. |
**trigged_by** | **string** | Identificador interno da operação que gerou o aviso: cobrança, saque, transferência, depósito ou infração. |
**created_at** | **\DateTime** | Quando a entrega foi criada. |
**delivered_at** | **\DateTime** | Quando o seu endpoint recebeu pela primeira vez. O reenvio não muda. &#x60;null&#x60; enquanto não foi entregue. |
**payload** | **object** | Corpo do aviso como foi enviado; é ele que o reenvio manda de novo. Passado o prazo de retenção depois do fim da entrega, vem mascarado, com a chave &#x60;_purgedAt&#x60;, e deixa de ser reenviável. |
**response_body** | **string** | Trecho da resposta do seu endpoint na última tentativa, até 500 caracteres, ou o motivo da falha quando ele não respondeu. &#x60;null&#x60; antes da primeira tentativa. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
