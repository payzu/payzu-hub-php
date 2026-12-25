# PayZu\Hub\WebhooksApi



All URIs are relative to https://api.hub.payzu.com.br/api/v1, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**deleteWebhook()**](WebhooksApi.md#deleteWebhook) | **DELETE** /transactions/webhooks/{webhookId} | Excluir endpoint de webhook |
| [**getCallbackSecret()**](WebhooksApi.md#getCallbackSecret) | **GET** /transactions/callback-secret | Consultar segredo de callback |
| [**getWebhookDeliveries()**](WebhooksApi.md#getWebhookDeliveries) | **GET** /transactions/webhooks/deliveries | Listar entregas de aviso |
| [**getWebhookDelivery()**](WebhooksApi.md#getWebhookDelivery) | **GET** /transactions/webhooks/deliveries/{deliveryId} | Consultar entrega de aviso |
| [**getWebhooks()**](WebhooksApi.md#getWebhooks) | **GET** /transactions/webhooks | Listar endpoints de webhook |
| [**postCallbackSecret()**](WebhooksApi.md#postCallbackSecret) | **POST** /transactions/callback-secret | Emitir segredo de callback |
| [**postCallbackSecretRotate()**](WebhooksApi.md#postCallbackSecretRotate) | **POST** /transactions/callback-secret/rotate | Rotacionar segredo de callback |
| [**postWebhook()**](WebhooksApi.md#postWebhook) | **POST** /transactions/webhooks | Cadastrar endpoint de webhook |
| [**postWebhookDeliveryResend()**](WebhooksApi.md#postWebhookDeliveryResend) | **POST** /transactions/webhooks/deliveries/{deliveryId}/resend | Reenviar entrega de aviso |
| [**postWebhookRotateSecret()**](WebhooksApi.md#postWebhookRotateSecret) | **POST** /transactions/webhooks/{webhookId}/rotate-secret | Rotacionar segredo de webhook |
| [**putWebhook()**](WebhooksApi.md#putWebhook) | **PUT** /transactions/webhooks/{webhookId} | Alterar endpoint de webhook |


## `deleteWebhook()`

```php
deleteWebhook($webhook_id)
```

Excluir endpoint de webhook

Escopo: `WEBHOOK_WRITE`.  Exclui o endpoint. Endpoint com entrega registrada não pode ser excluído; desative com `isActive: false`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure HTTP basic authorization: BasicAuth
$config = PayZu\Hub\Configuration::getDefaultConfiguration()
              ->setUsername('YOUR_USERNAME')
              ->setPassword('YOUR_PASSWORD');

// Configure Bearer authorization: BearerAuth
$config = PayZu\Hub\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new PayZu\Hub\Api\WebhooksApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$webhook_id = cmu6w1h0k000101s6ef34gh56; // string | Identificador do endpoint.

try {
    $apiInstance->deleteWebhook($webhook_id);
} catch (Exception $e) {
    echo 'Exception when calling WebhooksApi->deleteWebhook: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **webhook_id** | **string**| Identificador do endpoint. | |

### Return type

void (empty response body)

### Authorization

[BasicAuth](../../README.md#BasicAuth), [BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getCallbackSecret()`

```php
getCallbackSecret(): \PayZu\Hub\Model\CallbackSecretStatus
```

Consultar segredo de callback

Escopo: `WEBHOOK_READ`.  Diz se a conta já tem segredo de callback. O valor não é devolvido.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure HTTP basic authorization: BasicAuth
$config = PayZu\Hub\Configuration::getDefaultConfiguration()
              ->setUsername('YOUR_USERNAME')
              ->setPassword('YOUR_PASSWORD');

// Configure Bearer authorization: BearerAuth
$config = PayZu\Hub\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new PayZu\Hub\Api\WebhooksApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getCallbackSecret();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WebhooksApi->getCallbackSecret: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\PayZu\Hub\Model\CallbackSecretStatus**](../Model/CallbackSecretStatus.md)

### Authorization

[BasicAuth](../../README.md#BasicAuth), [BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getWebhookDeliveries()`

```php
getWebhookDeliveries($limit, $cursor, $webhook_id, $status, $event): \PayZu\Hub\Model\WebhookDeliveryList
```

Listar entregas de aviso

Escopo: `WEBHOOK_READ`.  Entregas dos avisos da conta, aos webhooks cadastrados e às `callbackUrl` das operações, da mais recente para a mais antiga, paginadas por cursor. Sem o corpo enviado nem a resposta do endpoint, que estão na consulta da entrega.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure HTTP basic authorization: BasicAuth
$config = PayZu\Hub\Configuration::getDefaultConfiguration()
              ->setUsername('YOUR_USERNAME')
              ->setPassword('YOUR_PASSWORD');

// Configure Bearer authorization: BearerAuth
$config = PayZu\Hub\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new PayZu\Hub\Api\WebhooksApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$limit = 56; // int | Itens por página, de 1 a 100.
$cursor = 'cursor_example'; // string | `nextCursor` da página anterior.
$webhook_id = 'webhook_id_example'; // string | Só as entregas de um webhook cadastrado.
$status = 'status_example'; // string | Estado da entrega.
$event = 'event_example'; // string | Evento avisado.

try {
    $result = $apiInstance->getWebhookDeliveries($limit, $cursor, $webhook_id, $status, $event);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WebhooksApi->getWebhookDeliveries: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **limit** | **int**| Itens por página, de 1 a 100. | [optional] |
| **cursor** | **string**| &#x60;nextCursor&#x60; da página anterior. | [optional] |
| **webhook_id** | **string**| Só as entregas de um webhook cadastrado. | [optional] |
| **status** | **string**| Estado da entrega. | [optional] |
| **event** | **string**| Evento avisado. | [optional] |

### Return type

[**\PayZu\Hub\Model\WebhookDeliveryList**](../Model/WebhookDeliveryList.md)

### Authorization

[BasicAuth](../../README.md#BasicAuth), [BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getWebhookDelivery()`

```php
getWebhookDelivery($delivery_id): \PayZu\Hub\Model\WebhookDeliveryDetail
```

Consultar entrega de aviso

Escopo: `WEBHOOK_READ`.  Uma entrega, com o corpo enviado e o trecho da resposta do seu endpoint. Entrega de outra conta responde o mesmo `404` de uma inexistente.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure HTTP basic authorization: BasicAuth
$config = PayZu\Hub\Configuration::getDefaultConfiguration()
              ->setUsername('YOUR_USERNAME')
              ->setPassword('YOUR_PASSWORD');

// Configure Bearer authorization: BearerAuth
$config = PayZu\Hub\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new PayZu\Hub\Api\WebhooksApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$delivery_id = cmu1r7x2k000701s6dlvr0007; // string | Identificador da entrega, o `X-Payzu-Delivery` do aviso.

try {
    $result = $apiInstance->getWebhookDelivery($delivery_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WebhooksApi->getWebhookDelivery: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **delivery_id** | **string**| Identificador da entrega, o &#x60;X-Payzu-Delivery&#x60; do aviso. | |

### Return type

[**\PayZu\Hub\Model\WebhookDeliveryDetail**](../Model/WebhookDeliveryDetail.md)

### Authorization

[BasicAuth](../../README.md#BasicAuth), [BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getWebhooks()`

```php
getWebhooks(): \PayZu\Hub\Model\Webhook[]
```

Listar endpoints de webhook

Escopo: `WEBHOOK_READ`.  Endpoints cadastrados na conta, do mais antigo para o mais novo. O segredo não é devolvido.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure HTTP basic authorization: BasicAuth
$config = PayZu\Hub\Configuration::getDefaultConfiguration()
              ->setUsername('YOUR_USERNAME')
              ->setPassword('YOUR_PASSWORD');

// Configure Bearer authorization: BearerAuth
$config = PayZu\Hub\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new PayZu\Hub\Api\WebhooksApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getWebhooks();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WebhooksApi->getWebhooks: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\PayZu\Hub\Model\Webhook[]**](../Model/Webhook.md)

### Authorization

[BasicAuth](../../README.md#BasicAuth), [BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `postCallbackSecret()`

```php
postCallbackSecret(): \PayZu\Hub\Model\CallbackSecret
```

Emitir segredo de callback

Escopo: `WEBHOOK_WRITE`.  Emite o segredo da conta que assina os avisos enviados à `callbackUrl` das operações. Sem ele, operação com `callbackUrl` é recusada. Já existindo segredo, responde `409`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure HTTP basic authorization: BasicAuth
$config = PayZu\Hub\Configuration::getDefaultConfiguration()
              ->setUsername('YOUR_USERNAME')
              ->setPassword('YOUR_PASSWORD');

// Configure Bearer authorization: BearerAuth
$config = PayZu\Hub\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new PayZu\Hub\Api\WebhooksApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->postCallbackSecret();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WebhooksApi->postCallbackSecret: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\PayZu\Hub\Model\CallbackSecret**](../Model/CallbackSecret.md)

### Authorization

[BasicAuth](../../README.md#BasicAuth), [BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `postCallbackSecretRotate()`

```php
postCallbackSecretRotate(): \PayZu\Hub\Model\CallbackSecret
```

Rotacionar segredo de callback

Escopo: `WEBHOOK_WRITE`.  Gera um segredo de callback novo. O anterior para de valer na hora.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure HTTP basic authorization: BasicAuth
$config = PayZu\Hub\Configuration::getDefaultConfiguration()
              ->setUsername('YOUR_USERNAME')
              ->setPassword('YOUR_PASSWORD');

// Configure Bearer authorization: BearerAuth
$config = PayZu\Hub\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new PayZu\Hub\Api\WebhooksApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->postCallbackSecretRotate();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WebhooksApi->postCallbackSecretRotate: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\PayZu\Hub\Model\CallbackSecret**](../Model/CallbackSecret.md)

### Authorization

[BasicAuth](../../README.md#BasicAuth), [BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `postWebhook()`

```php
postWebhook($create_webhook): \PayZu\Hub\Model\WebhookCreated
```

Cadastrar endpoint de webhook

Escopo: `WEBHOOK_WRITE`.  Cadastra um endpoint e devolve o segredo que assina os avisos. O segredo só aparece nesta resposta.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure HTTP basic authorization: BasicAuth
$config = PayZu\Hub\Configuration::getDefaultConfiguration()
              ->setUsername('YOUR_USERNAME')
              ->setPassword('YOUR_PASSWORD');

// Configure Bearer authorization: BearerAuth
$config = PayZu\Hub\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new PayZu\Hub\Api\WebhooksApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_webhook = {"url":"https://sualoja.com.br/webhooks/payzu","events":["PAYMENT_PAID","PAYMENT_EXPIRED","WITHDRAW_COMPLETED","WITHDRAW_FAILED"]}; // \PayZu\Hub\Model\CreateWebhook

try {
    $result = $apiInstance->postWebhook($create_webhook);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WebhooksApi->postWebhook: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **create_webhook** | [**\PayZu\Hub\Model\CreateWebhook**](../Model/CreateWebhook.md)|  | |

### Return type

[**\PayZu\Hub\Model\WebhookCreated**](../Model/WebhookCreated.md)

### Authorization

[BasicAuth](../../README.md#BasicAuth), [BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `postWebhookDeliveryResend()`

```php
postWebhookDeliveryResend($delivery_id): \PayZu\Hub\Model\WebhookDeliveryDetail
```

Reenviar entrega de aviso

Escopo: `WEBHOOK_WRITE`.  Manda de novo o mesmo corpo, com o mesmo `X-Payzu-Delivery`, assinado com o segredo atual, e devolve a entrega já com o resultado desta tentativa. Uma entrega `DELIVERED` continua `DELIVERED` mesmo se o reenvio falhar. Cota: 20 reenvios por minuto por conta.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure HTTP basic authorization: BasicAuth
$config = PayZu\Hub\Configuration::getDefaultConfiguration()
              ->setUsername('YOUR_USERNAME')
              ->setPassword('YOUR_PASSWORD');

// Configure Bearer authorization: BearerAuth
$config = PayZu\Hub\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new PayZu\Hub\Api\WebhooksApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$delivery_id = cmu1r7x2k000701s6dlvr0007; // string | Identificador da entrega, o `X-Payzu-Delivery` do aviso.

try {
    $result = $apiInstance->postWebhookDeliveryResend($delivery_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WebhooksApi->postWebhookDeliveryResend: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **delivery_id** | **string**| Identificador da entrega, o &#x60;X-Payzu-Delivery&#x60; do aviso. | |

### Return type

[**\PayZu\Hub\Model\WebhookDeliveryDetail**](../Model/WebhookDeliveryDetail.md)

### Authorization

[BasicAuth](../../README.md#BasicAuth), [BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `postWebhookRotateSecret()`

```php
postWebhookRotateSecret($webhook_id): \PayZu\Hub\Model\WebhookSecretRotated
```

Rotacionar segredo de webhook

Escopo: `WEBHOOK_WRITE`.  Gera um segredo novo para o endpoint e o devolve só nesta resposta. O segredo anterior segue assinando os avisos por 24 horas, em `X-Payzu-Signature-Previous`. Rotacionar de novo nesse prazo, ou trocar a URL do endpoint, encerra na hora a validade do anterior.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure HTTP basic authorization: BasicAuth
$config = PayZu\Hub\Configuration::getDefaultConfiguration()
              ->setUsername('YOUR_USERNAME')
              ->setPassword('YOUR_PASSWORD');

// Configure Bearer authorization: BearerAuth
$config = PayZu\Hub\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new PayZu\Hub\Api\WebhooksApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$webhook_id = cmu6w1h0k000101s6ef34gh56; // string | Identificador do endpoint.

try {
    $result = $apiInstance->postWebhookRotateSecret($webhook_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WebhooksApi->postWebhookRotateSecret: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **webhook_id** | **string**| Identificador do endpoint. | |

### Return type

[**\PayZu\Hub\Model\WebhookSecretRotated**](../Model/WebhookSecretRotated.md)

### Authorization

[BasicAuth](../../README.md#BasicAuth), [BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `putWebhook()`

```php
putWebhook($webhook_id, $update_webhook): \PayZu\Hub\Model\Webhook
```

Alterar endpoint de webhook

Escopo: `WEBHOOK_WRITE`.  Altera a URL, os eventos ou o estado do endpoint. Envie ao menos um campo. `isActive: false` para os avisos ao endpoint na hora.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure HTTP basic authorization: BasicAuth
$config = PayZu\Hub\Configuration::getDefaultConfiguration()
              ->setUsername('YOUR_USERNAME')
              ->setPassword('YOUR_PASSWORD');

// Configure Bearer authorization: BearerAuth
$config = PayZu\Hub\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new PayZu\Hub\Api\WebhooksApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$webhook_id = cmu6w1h0k000101s6ef34gh56; // string | Identificador do endpoint.
$update_webhook = {"isActive":false}; // \PayZu\Hub\Model\UpdateWebhook

try {
    $result = $apiInstance->putWebhook($webhook_id, $update_webhook);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WebhooksApi->putWebhook: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **webhook_id** | **string**| Identificador do endpoint. | |
| **update_webhook** | [**\PayZu\Hub\Model\UpdateWebhook**](../Model/UpdateWebhook.md)|  | |

### Return type

[**\PayZu\Hub\Model\Webhook**](../Model/Webhook.md)

### Authorization

[BasicAuth](../../README.md#BasicAuth), [BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
