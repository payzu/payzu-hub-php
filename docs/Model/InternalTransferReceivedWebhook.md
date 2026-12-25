# InternalTransferReceivedWebhook

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**event** | **string** | Evento. O mesmo de &#x60;X-Payzu-Event&#x60;. |
**id** | **string** | Identificador da entrega, o mesmo de &#x60;X-Payzu-Delivery&#x60;. Igual em todas as tentativas e no reenvio. |
**event_id** | **string** | Identificador do evento, o mesmo de &#x60;X-Payzu-Event-Id&#x60;. Igual em todos os destinos do mesmo evento, em todas as tentativas e no reenvio. Use para não processar o mesmo evento duas vezes. |
**sent_at** | **\DateTime** | Quando a primeira tentativa foi montada. Não muda na retentativa nem no reenvio. |
**account_id** | **string** | Conta que produziu o evento. |
**data** | [**\PayZu\Hub\Model\InternalTransferReceivedEvent**](InternalTransferReceivedEvent.md) | Corpo do evento. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
