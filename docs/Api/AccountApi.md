# PayZu\Hub\AccountApi



All URIs are relative to https://api.hub.payzu.com.br/api/v1, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getAccount()**](AccountApi.md#getAccount) | **GET** /transactions/account | Consultar a conta |
| [**getBalance()**](AccountApi.md#getBalance) | **GET** /transactions/balance | Consultar saldo |
| [**getLimits()**](AccountApi.md#getLimits) | **GET** /transactions/limits | Consultar limites e tarifas |
| [**getMetrics()**](AccountApi.md#getMetrics) | **GET** /transactions/metrics | Consultar métricas |
| [**getStatement()**](AccountApi.md#getStatement) | **GET** /transactions/statement | Consultar extrato |


## `getAccount()`

```php
getAccount(): \PayZu\Hub\Model\MerchantAccount
```

Consultar a conta

Retorna os dados da conta vinculada à credencial: identificador, situação operacional, operações bloqueadas, titular e dados bancários.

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


$apiInstance = new PayZu\Hub\Api\AccountApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getAccount();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AccountApi->getAccount: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\PayZu\Hub\Model\MerchantAccount**](../Model/MerchantAccount.md)

### Authorization

[BasicAuth](../../README.md#BasicAuth), [BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getBalance()`

```php
getBalance(): \PayZu\Hub\Model\Balance
```

Consultar saldo

Escopo: `STATEMENT_READ`.  Saldo disponível e bloqueado. `available` é o total das linhas do extrato.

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


$apiInstance = new PayZu\Hub\Api\AccountApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getBalance();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AccountApi->getBalance: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\PayZu\Hub\Model\Balance**](../Model/Balance.md)

### Authorization

[BasicAuth](../../README.md#BasicAuth), [BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getLimits()`

```php
getLimits(): \PayZu\Hub\Model\AccountLimits
```

Consultar limites e tarifas

Escopo: `STATEMENT_READ`.  Limites, tarifas e tetos diários vigentes para a conta, já resolvidos. Valores em centavos e percentuais em basis points.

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


$apiInstance = new PayZu\Hub\Api\AccountApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getLimits();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AccountApi->getLimits: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\PayZu\Hub\Model\AccountLimits**](../Model/AccountLimits.md)

### Authorization

[BasicAuth](../../README.md#BasicAuth), [BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getMetrics()`

```php
getMetrics($date_from, $date_to): \PayZu\Hub\Model\AccountMetrics
```

Consultar métricas

Escopo: `STATEMENT_READ`.  Números do período: cobranças, conversão, estornos, contestações, saques, depósitos e tarifas. Calculado a cada chamada, sem cache.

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


$apiInstance = new PayZu\Hub\Api\AccountApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$date_from = 2026-09-01; // string | Início do período. Sem `dateFrom` e `dateTo`, vale os últimos 30 dias.
$date_to = 2026-09-30; // string | Fim do período. ISO 8601 ou `AAAA-MM-DD`.

try {
    $result = $apiInstance->getMetrics($date_from, $date_to);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AccountApi->getMetrics: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **date_from** | **string**| Início do período. Sem &#x60;dateFrom&#x60; e &#x60;dateTo&#x60;, vale os últimos 30 dias. | [optional] |
| **date_to** | **string**| Fim do período. ISO 8601 ou &#x60;AAAA-MM-DD&#x60;. | [optional] |

### Return type

[**\PayZu\Hub\Model\AccountMetrics**](../Model/AccountMetrics.md)

### Authorization

[BasicAuth](../../README.md#BasicAuth), [BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getStatement()`

```php
getStatement($limit, $cursor, $date_from, $date_to, $amount, $end_to_end_id, $document, $name, $status, $sort_by, $sort_direction): \PayZu\Hub\Model\Statement
```

Consultar extrato

Escopo: `STATEMENT_READ`.  Lançamentos que mexeram no saldo disponível, paginados por cursor. Cada linha é um lançamento, não uma operação: a cobrança paga entra já sem a tarifa e o saque entra como reserva de `amount + serviceFee`. Os filtros valem juntos, e parâmetro desconhecido responde `400`.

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


$apiInstance = new PayZu\Hub\Api\AccountApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$limit = 56; // int | Itens por página, de 1 a 100.
$cursor = 'cursor_example'; // string | `nextCursor` da página anterior.
$date_from = 'date_from_example'; // string | Início do período, sobre a data de criação. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília.
$date_to = 'date_to_example'; // string | Fim do período, sobre a data de criação. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília.
$amount = 56; // int | Valor em centavos, sem sinal. Casa a entrada e a saída desse valor, e também o valor bruto da operação.
$end_to_end_id = 'end_to_end_id_example'; // string | End-to-end do Pix.
$document = 'document_example'; // string | Documento de quem pagou; pontuação é ignorada. Nas saídas, busca na chave de destino.
$name = 'name_example'; // string | A partir de 2 caracteres, sem diferenciar maiúsculas. Nome de quem pagou nas entradas, chave nas saídas.
$status = 'status_example'; // string | `PROCESSING`, `SETTLED` e `RETURNED` filtram pelo `status` da linha e trazem só as linhas com esse valor: em andamento, concluída, ou recusada ou cancelada, com o valor de volta ao saldo. Só linhas de saque, de pagamento de QR Code, de estorno e de transferência têm `status`. Com eles, a página pode vir com menos itens que o `limit`, ou vazia, e ainda trazer `nextCursor`. Os outros cinco filtram pelo estado da operação de origem, não pelo `status` da linha, e trazem todas as linhas dela. `PENDING`: cobrança aguardando pagamento ou saque sem desfecho. `COMPLETED`: cobrança paga, saque pago ou Pix recebido. `CANCELED`: cobrança vencida ou saque recusado. `REFUNDED`: cobrança com estorno concluído. `WAITING_FOR_REFUND`: cobrança com estorno em andamento. Com estes cinco, linhas de transferência e de contestação ficam de fora.
$sort_by = 'sort_by_example'; // string | Campo de ordenação.
$sort_direction = 'sort_direction_example'; // string | Direção da ordenação.

try {
    $result = $apiInstance->getStatement($limit, $cursor, $date_from, $date_to, $amount, $end_to_end_id, $document, $name, $status, $sort_by, $sort_direction);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AccountApi->getStatement: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **limit** | **int**| Itens por página, de 1 a 100. | [optional] |
| **cursor** | **string**| &#x60;nextCursor&#x60; da página anterior. | [optional] |
| **date_from** | **string**| Início do período, sobre a data de criação. ISO 8601 ou &#x60;AAAA-MM-DD&#x60;; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. | [optional] |
| **date_to** | **string**| Fim do período, sobre a data de criação. ISO 8601 ou &#x60;AAAA-MM-DD&#x60;; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. | [optional] |
| **amount** | **int**| Valor em centavos, sem sinal. Casa a entrada e a saída desse valor, e também o valor bruto da operação. | [optional] |
| **end_to_end_id** | **string**| End-to-end do Pix. | [optional] |
| **document** | **string**| Documento de quem pagou; pontuação é ignorada. Nas saídas, busca na chave de destino. | [optional] |
| **name** | **string**| A partir de 2 caracteres, sem diferenciar maiúsculas. Nome de quem pagou nas entradas, chave nas saídas. | [optional] |
| **status** | **string**| &#x60;PROCESSING&#x60;, &#x60;SETTLED&#x60; e &#x60;RETURNED&#x60; filtram pelo &#x60;status&#x60; da linha e trazem só as linhas com esse valor: em andamento, concluída, ou recusada ou cancelada, com o valor de volta ao saldo. Só linhas de saque, de pagamento de QR Code, de estorno e de transferência têm &#x60;status&#x60;. Com eles, a página pode vir com menos itens que o &#x60;limit&#x60;, ou vazia, e ainda trazer &#x60;nextCursor&#x60;. Os outros cinco filtram pelo estado da operação de origem, não pelo &#x60;status&#x60; da linha, e trazem todas as linhas dela. &#x60;PENDING&#x60;: cobrança aguardando pagamento ou saque sem desfecho. &#x60;COMPLETED&#x60;: cobrança paga, saque pago ou Pix recebido. &#x60;CANCELED&#x60;: cobrança vencida ou saque recusado. &#x60;REFUNDED&#x60;: cobrança com estorno concluído. &#x60;WAITING_FOR_REFUND&#x60;: cobrança com estorno em andamento. Com estes cinco, linhas de transferência e de contestação ficam de fora. | [optional] |
| **sort_by** | **string**| Campo de ordenação. | [optional] |
| **sort_direction** | **string**| Direção da ordenação. | [optional] |

### Return type

[**\PayZu\Hub\Model\Statement**](../Model/Statement.md)

### Authorization

[BasicAuth](../../README.md#BasicAuth), [BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
