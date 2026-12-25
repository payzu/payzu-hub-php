# Infraction

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**protocol** | **string** | Protocolo da contestação. É o identificador usado na consulta e nos webhooks. |
**type** | **string** | Motivo alegado. |
**status** | **string** | Etapa da contestação. &#x60;OPEN&#x60;, &#x60;CLOSED&#x60; e &#x60;CANCELLED&#x60; movem dinheiro; as demais são etapas entre os bancos. A cancelada devolve o valor bloqueado inteiro, sem taxa de análise. |
**reported_by** | **string** | Ponta que abriu a contestação. |
**report_details** | **string** | Relato de quem abriu. |
**analysis_result** | **string** | Desfecho, quando &#x60;CLOSED&#x60;. &#x60;AGREED&#x60;: procedente, o valor volta ao pagador. &#x60;DISAGREED&#x60;: improcedente, o valor fica com você. |
**analysis_details** | **string** | Justificativa do desfecho. |
**end_to_end_id** | **string** | End-to-end do Pix contestado. |
**blocked_amount** | **int** | Valor separado do disponível enquanto a análise corre. Em centavos. |
**fee_charged** | **int** | Taxa de análise cobrada. &#x60;0&#x60; até o desfecho. Em centavos. |
**settled_amount** | **int** | Quanto voltou ao pagador. &#x60;0&#x60; até o desfecho. Em centavos. |
**reported_at** | **\DateTime** | Quando foi aberta. |
**due_at** | **\DateTime** | Prazo para responder. &#x60;null&#x60; quando não há. |
**closed_at** | **\DateTime** | Quando foi encerrada. |
**origin** | [**\PayZu\Hub\Model\InfractionOrigin**](InfractionOrigin.md) | Operação contestada. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
