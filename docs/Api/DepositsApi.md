# PayZu\Hub\DepositsApi



All URIs are relative to https://api.hub.payzu.com.br/api/v1, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getDeposit()**](DepositsApi.md#getDeposit) | **GET** /transactions/deposit/{depositId} | Consultar depósito |
| [**getDepositReceipt()**](DepositsApi.md#getDepositReceipt) | **GET** /transactions/deposit/{depositId}/receipt | Comprovante do depósito |
| [**getDeposits()**](DepositsApi.md#getDeposits) | **GET** /transactions/deposit | Listar depósitos |
| [**postDepositRefund()**](DepositsApi.md#postDepositRefund) | **POST** /transactions/deposit/{depositId}/refund | Devolver depósito |


## `getDeposit()`

```php
getDeposit($deposit_id): \PayZu\Hub\Model\Deposit
```

Consultar depósito

Escopo: `DEPOSIT_READ`.  Pix recebido numa chave da conta sem cobrança. O `id` vem no webhook `DEPOSIT_RECEIVED`.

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


$apiInstance = new PayZu\Hub\Api\DepositsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$deposit_id = cmu4a1b2c000001s6xyz98765; // string | Identificador do depósito.

try {
    $result = $apiInstance->getDeposit($deposit_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DepositsApi->getDeposit: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **deposit_id** | **string**| Identificador do depósito. | |

### Return type

[**\PayZu\Hub\Model\Deposit**](../Model/Deposit.md)

### Authorization

[BasicAuth](../../README.md#BasicAuth), [BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getDepositReceipt()`

```php
getDepositReceipt($deposit_id): \PayZu\Hub\Model\Receipt
```

Comprovante do depósito

Escopo: `DEPOSIT_READ`.  PDF do comprovante, em base64.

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


$apiInstance = new PayZu\Hub\Api\DepositsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$deposit_id = cmu4a1b2c000001s6xyz98765; // string | Identificador do depósito.

try {
    $result = $apiInstance->getDepositReceipt($deposit_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DepositsApi->getDepositReceipt: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **deposit_id** | **string**| Identificador do depósito. | |

### Return type

[**\PayZu\Hub\Model\Receipt**](../Model/Receipt.md)

### Authorization

[BasicAuth](../../README.md#BasicAuth), [BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getDeposits()`

```php
getDeposits($limit, $cursor, $end_to_end_id, $date_from, $date_to, $sort_direction): \PayZu\Hub\Model\DepositList
```

Listar depósitos

Escopo: `DEPOSIT_READ`.  Pix recebidos nas chaves da conta sem cobrança, do mais recente para o mais antigo pela data do recebimento, paginados por cursor. Cada item tem a forma da consulta do depósito.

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


$apiInstance = new PayZu\Hub\Api\DepositsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$limit = 56; // int | Itens por página, de 1 a 100.
$cursor = 'cursor_example'; // string | `nextCursor` da página anterior.
$end_to_end_id = 'end_to_end_id_example'; // string | Identificador end-to-end do Pix, exato.
$date_from = 'date_from_example'; // string | Início do período, sobre a data do recebimento. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília.
$date_to = 'date_to_example'; // string | Fim do período, sobre a data do recebimento. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília.
$sort_direction = 'sort_direction_example'; // string | O sentido da ordem pela data da lista: `desc` (padrão) do mais recente para o mais antigo, `asc` do mais antigo para o mais recente. O desempate é pelo identificador, no mesmo sentido.

try {
    $result = $apiInstance->getDeposits($limit, $cursor, $end_to_end_id, $date_from, $date_to, $sort_direction);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DepositsApi->getDeposits: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **limit** | **int**| Itens por página, de 1 a 100. | [optional] |
| **cursor** | **string**| &#x60;nextCursor&#x60; da página anterior. | [optional] |
| **end_to_end_id** | **string**| Identificador end-to-end do Pix, exato. | [optional] |
| **date_from** | **string**| Início do período, sobre a data do recebimento. ISO 8601 ou &#x60;AAAA-MM-DD&#x60;; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. | [optional] |
| **date_to** | **string**| Fim do período, sobre a data do recebimento. ISO 8601 ou &#x60;AAAA-MM-DD&#x60;; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. | [optional] |
| **sort_direction** | **string**| O sentido da ordem pela data da lista: &#x60;desc&#x60; (padrão) do mais recente para o mais antigo, &#x60;asc&#x60; do mais antigo para o mais recente. O desempate é pelo identificador, no mesmo sentido. | [optional] |

### Return type

[**\PayZu\Hub\Model\DepositList**](../Model/DepositList.md)

### Authorization

[BasicAuth](../../README.md#BasicAuth), [BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `postDepositRefund()`

```php
postDepositRefund($deposit_id, $idempotency_key, $create_refund): \PayZu\Hub\Model\DepositRefunded
```

Devolver depósito

Escopo: `REFUND`.  Devolve ao pagador um Pix recebido sem cobrança. A TED recebida não aceita devolução: o pedido responde `422` `REFUND_TED_NOT_SUPPORTED`, ou `DEPOSIT_BLOCKED` se o depósito estiver retido. Liberar o depósito e pedir de novo vale só para o Pix: a TED liberada segue recusada com `REFUND_TED_NOT_SUPPORTED`. Sem corpo ou sem `amount`, devolve o que resta. Corpo que não é JSON válido responde `400` `SCHEMA_MALFORMED_BODY`, e campo diferente de `amount` responde `400` `SCHEMA_INVALID`. A tarifa de estorno é somada por cima. Uma devolução de cada vez, e nenhuma enquanto o depósito estiver retido; o desfecho chega pelos webhooks `REFUND_COMPLETED` ou `REFUND_FAILED`, com `depositId`. Com `Idempotency-Key`, repetir o pedido depois de um `502` ou de um tempo esgotado devolve a mesma tentativa, sem uma segunda devolução.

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


$apiInstance = new PayZu\Hub\Api\DepositsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$deposit_id = cmu4a1b2c000001s6xyz98765; // string | Identificador do depósito.
$idempotency_key = 5f0c1d2e-8a7b-4c3d-9e1f-2a3b4c5d6e7f; // string | Valor único por pedido de devolução, de 1 a 255 caracteres ASCII visíveis, sem espaço. Repetir a chave com o mesmo pedido (o mesmo depósito e o mesmo `amount`, ou de novo sem `amount`) devolve a tentativa original no estado em que está, sem novo envio ao banco; com outro pedido, `409`. Vale por conta, sem expiração. Sem a chave, o pedido ainda é aceito, e a resposta traz `Deprecation` e `Sunset`; a partir de 1º de fevereiro de 2027, sem ela a resposta é `400 REFUND_MISSING_IDEMPOTENCY_KEY`. Se a operação da chave foi recusada, a repetição responde `409 REFUND_ALREADY_REFUSED`, e tentar de novo pede outra chave.
$create_refund = {amount=1000}; // \PayZu\Hub\Model\CreateRefund

try {
    $result = $apiInstance->postDepositRefund($deposit_id, $idempotency_key, $create_refund);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DepositsApi->postDepositRefund: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **deposit_id** | **string**| Identificador do depósito. | |
| **idempotency_key** | **string**| Valor único por pedido de devolução, de 1 a 255 caracteres ASCII visíveis, sem espaço. Repetir a chave com o mesmo pedido (o mesmo depósito e o mesmo &#x60;amount&#x60;, ou de novo sem &#x60;amount&#x60;) devolve a tentativa original no estado em que está, sem novo envio ao banco; com outro pedido, &#x60;409&#x60;. Vale por conta, sem expiração. Sem a chave, o pedido ainda é aceito, e a resposta traz &#x60;Deprecation&#x60; e &#x60;Sunset&#x60;; a partir de 1º de fevereiro de 2027, sem ela a resposta é &#x60;400 REFUND_MISSING_IDEMPOTENCY_KEY&#x60;. Se a operação da chave foi recusada, a repetição responde &#x60;409 REFUND_ALREADY_REFUSED&#x60;, e tentar de novo pede outra chave. | [optional] |
| **create_refund** | [**\PayZu\Hub\Model\CreateRefund**](../Model/CreateRefund.md)|  | [optional] |

### Return type

[**\PayZu\Hub\Model\DepositRefunded**](../Model/DepositRefunded.md)

### Authorization

[BasicAuth](../../README.md#BasicAuth), [BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
