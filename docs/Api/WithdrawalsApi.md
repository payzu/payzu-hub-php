# PayZu\Hub\WithdrawalsApi



All URIs are relative to https://api.hub.payzu.com.br/api/v1, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getWithdraw()**](WithdrawalsApi.md#getWithdraw) | **GET** /transactions/withdraw/{withdrawId} | Consultar saque |
| [**getWithdrawReceipt()**](WithdrawalsApi.md#getWithdrawReceipt) | **GET** /transactions/withdraw/{withdrawId}/receipt | Comprovante do saque |
| [**getWithdraws()**](WithdrawalsApi.md#getWithdraws) | **GET** /transactions/withdraw | Listar saques |
| [**postWithdraw()**](WithdrawalsApi.md#postWithdraw) | **POST** /transactions/withdraw | Sacar para chave Pix |


## `getWithdraw()`

```php
getWithdraw($withdraw_id): \PayZu\Hub\Model\WithdrawDetail
```

Consultar saque

Escopo: `WITHDRAW_READ`.  Saque ou pagamento de QR Code, com o ciclo completo. Aceita o `id` do saque e o `withdrawId` dos webhooks.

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


$apiInstance = new PayZu\Hub\Api\WithdrawalsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$withdraw_id = P20261005114011R4D8TN2WQZC127431; // string | Identificador do saque ou do pagamento de QR Code.

try {
    $result = $apiInstance->getWithdraw($withdraw_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WithdrawalsApi->getWithdraw: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **withdraw_id** | **string**| Identificador do saque ou do pagamento de QR Code. | |

### Return type

[**\PayZu\Hub\Model\WithdrawDetail**](../Model/WithdrawDetail.md)

### Authorization

[BasicAuth](../../README.md#BasicAuth), [BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getWithdrawReceipt()`

```php
getWithdrawReceipt($withdraw_id): \PayZu\Hub\Model\Receipt
```

Comprovante do saque

Escopo: `WITHDRAW_READ`.  PDF do comprovante, em base64. Só para saque `CONFIRMED`.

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


$apiInstance = new PayZu\Hub\Api\WithdrawalsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$withdraw_id = P20261005114011R4D8TN2WQZC127431; // string | Identificador do saque ou do pagamento de QR Code.

try {
    $result = $apiInstance->getWithdrawReceipt($withdraw_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WithdrawalsApi->getWithdrawReceipt: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **withdraw_id** | **string**| Identificador do saque ou do pagamento de QR Code. | |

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

## `getWithdraws()`

```php
getWithdraws($limit, $cursor, $status, $date_from, $date_to, $end_to_end_id, $date_field, $sort_direction): \PayZu\Hub\Model\WithdrawList
```

Listar saques

Escopo: `WITHDRAW_READ`.  Saques e pagamentos de QR Code da conta, do mais recente para o mais antigo, paginados por cursor. A chave de destino vem mascarada.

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


$apiInstance = new PayZu\Hub\Api\WithdrawalsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$limit = 56; // int | Itens por página, de 1 a 100.
$cursor = 'cursor_example'; // string | `nextCursor` da página anterior.
$status = 'status_example'; // string | Estado da operação: `PROCESSING`, `CONFIRMED` ou `FAILED`.
$date_from = 'date_from_example'; // string | Início do período, sobre a data de criação. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília.
$date_to = 'date_to_example'; // string | Fim do período, sobre a data de criação. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília.
$end_to_end_id = 'end_to_end_id_example'; // string | Identificador end-to-end do Pix, exato.
$date_field = 'date_field_example'; // string | A data que o período (`dateFrom`/`dateTo`) e a ordem usam: `createdAt` (padrão), o pedido; ou `confirmedAt`, a chegada do dinheiro ao destino. Com `confirmedAt` só vêm saques confirmados, mesmo sem período: o que falhou ou ainda está a caminho não tem a data.
$sort_direction = 'sort_direction_example'; // string | O sentido da ordem pela data da lista: `desc` (padrão) do mais recente para o mais antigo, `asc` do mais antigo para o mais recente. O desempate é pelo identificador, no mesmo sentido.

try {
    $result = $apiInstance->getWithdraws($limit, $cursor, $status, $date_from, $date_to, $end_to_end_id, $date_field, $sort_direction);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WithdrawalsApi->getWithdraws: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **limit** | **int**| Itens por página, de 1 a 100. | [optional] |
| **cursor** | **string**| &#x60;nextCursor&#x60; da página anterior. | [optional] |
| **status** | **string**| Estado da operação: &#x60;PROCESSING&#x60;, &#x60;CONFIRMED&#x60; ou &#x60;FAILED&#x60;. | [optional] |
| **date_from** | **string**| Início do período, sobre a data de criação. ISO 8601 ou &#x60;AAAA-MM-DD&#x60;; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. | [optional] |
| **date_to** | **string**| Fim do período, sobre a data de criação. ISO 8601 ou &#x60;AAAA-MM-DD&#x60;; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. | [optional] |
| **end_to_end_id** | **string**| Identificador end-to-end do Pix, exato. | [optional] |
| **date_field** | **string**| A data que o período (&#x60;dateFrom&#x60;/&#x60;dateTo&#x60;) e a ordem usam: &#x60;createdAt&#x60; (padrão), o pedido; ou &#x60;confirmedAt&#x60;, a chegada do dinheiro ao destino. Com &#x60;confirmedAt&#x60; só vêm saques confirmados, mesmo sem período: o que falhou ou ainda está a caminho não tem a data. | [optional] |
| **sort_direction** | **string**| O sentido da ordem pela data da lista: &#x60;desc&#x60; (padrão) do mais recente para o mais antigo, &#x60;asc&#x60; do mais antigo para o mais recente. O desempate é pelo identificador, no mesmo sentido. | [optional] |

### Return type

[**\PayZu\Hub\Model\WithdrawList**](../Model/WithdrawList.md)

### Authorization

[BasicAuth](../../README.md#BasicAuth), [BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `postWithdraw()`

```php
postWithdraw($create_withdraw, $idempotency_key): \PayZu\Hub\Model\Withdraw
```

Sacar para chave Pix

Escopo: `WITHDRAW`.  Envia dinheiro da conta para uma chave Pix. `amount` é o que chega; a tarifa é somada por cima e debitada junto. A resposta `201` não é dinheiro entregue: a confirmação vem pelo webhook `WITHDRAW_COMPLETED` e a falha por `WITHDRAW_FAILED`. Cota: 5 por minuto por credencial e 10 por conta, somados com pagamento de QR Code e estorno.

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


$apiInstance = new PayZu\Hub\Api\WithdrawalsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_withdraw = {"amount":10000,"pixKey":"fulano@exemplo.com","pixKeyType":"EMAIL","comment":"Repasse semanal","externalRef":"repasse-0917","metadata":{"fornecedor":"F-88"}}; // \PayZu\Hub\Model\CreateWithdraw
$idempotency_key = 3d6f0a2b-9c1e-4f7a-8b5d-2e4c6a8f0b1d; // string | Valor único por operação, de 1 a 255 caracteres ASCII visíveis, sem espaço. Repetir a chave com o mesmo valor e destino retorna a operação original; com outro valor ou destino, `409`. `comment`, `callbackUrl`, `externalRef` e `metadata` ficam fora da comparação. Vale por conta, sem expiração. Sem a chave, o pedido ainda é aceito, e a resposta traz `Deprecation` e `Sunset`; a partir de 1º de fevereiro de 2027, sem ela a resposta é `400 WITHDRAW_MISSING_IDEMPOTENCY_KEY`. Se a operação da chave foi recusada, a repetição responde `409 WITHDRAW_ALREADY_REFUSED`, e tentar de novo pede outra chave.

try {
    $result = $apiInstance->postWithdraw($create_withdraw, $idempotency_key);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WithdrawalsApi->postWithdraw: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **create_withdraw** | [**\PayZu\Hub\Model\CreateWithdraw**](../Model/CreateWithdraw.md)|  | |
| **idempotency_key** | **string**| Valor único por operação, de 1 a 255 caracteres ASCII visíveis, sem espaço. Repetir a chave com o mesmo valor e destino retorna a operação original; com outro valor ou destino, &#x60;409&#x60;. &#x60;comment&#x60;, &#x60;callbackUrl&#x60;, &#x60;externalRef&#x60; e &#x60;metadata&#x60; ficam fora da comparação. Vale por conta, sem expiração. Sem a chave, o pedido ainda é aceito, e a resposta traz &#x60;Deprecation&#x60; e &#x60;Sunset&#x60;; a partir de 1º de fevereiro de 2027, sem ela a resposta é &#x60;400 WITHDRAW_MISSING_IDEMPOTENCY_KEY&#x60;. Se a operação da chave foi recusada, a repetição responde &#x60;409 WITHDRAW_ALREADY_REFUSED&#x60;, e tentar de novo pede outra chave. | [optional] |

### Return type

[**\PayZu\Hub\Model\Withdraw**](../Model/Withdraw.md)

### Authorization

[BasicAuth](../../README.md#BasicAuth), [BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
