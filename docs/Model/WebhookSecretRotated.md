# WebhookSecretRotated

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Identificador do endpoint. |
**url** | **string** | URL do endpoint. |
**events** | **string[]** | Eventos assinados. |
**is_active** | **bool** | Se o endpoint recebe avisos. |
**created_at** | **\DateTime** | Data e hora em ISO 8601, UTC. |
**updated_at** | **\DateTime** | Data e hora em ISO 8601, UTC. |
**secret** | **string** | Segredo novo do endpoint. Assina os avisos e só aparece nesta resposta. |
**previous_secret_expires_at** | **\DateTime** | Até quando o segredo anterior também assina os avisos, em &#x60;X-Payzu-Signature-Previous&#x60;: 24 horas depois da rotação. ISO 8601, UTC. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
