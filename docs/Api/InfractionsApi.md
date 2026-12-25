# PayZu\Hub\InfractionsApi



All URIs are relative to https://api.hub.payzu.com.br/api/v1, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getInfraction()**](InfractionsApi.md#getInfraction) | **GET** /transactions/infractions/{protocol} | Consultar contestação MED |
| [**getInfractions()**](InfractionsApi.md#getInfractions) | **GET** /transactions/infractions | Listar contestações MED |


## `getInfraction()`

```php
getInfraction($protocol): \PayZu\Hub\Model\Infraction
```

Consultar contestação MED

Escopo: `INFRACTION_READ`.  Contestação pelo protocolo, que vem no webhook `INFRACTION_OPENED`.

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


$apiInstance = new PayZu\Hub\Api\InfractionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$protocol = b1c2d3e4-5f60-4a7b-8c9d-0e1f2a3b4c5d; // string | Protocolo da contestação.

try {
    $result = $apiInstance->getInfraction($protocol);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InfractionsApi->getInfraction: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **protocol** | **string**| Protocolo da contestação. | |

### Return type

[**\PayZu\Hub\Model\Infraction**](../Model/Infraction.md)

### Authorization

[BasicAuth](../../README.md#BasicAuth), [BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getInfractions()`

```php
getInfractions($limit, $cursor, $date_from, $date_to, $status, $open, $type, $analysis_result, $sort_direction): \PayZu\Hub\Model\InfractionList
```

Listar contestações MED

Escopo: `INFRACTION_READ`.  Contestações abertas contra a conta, da mais recente para a mais antiga pela data de abertura, paginadas por cursor. A resposta a uma contestação é feita no painel.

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


$apiInstance = new PayZu\Hub\Api\InfractionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$limit = 56; // int | Itens por página, de 1 a 100.
$cursor = 'cursor_example'; // string | `nextCursor` da página anterior.
$date_from = 'date_from_example'; // string | Início do período, sobre a data de abertura. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília.
$date_to = 'date_to_example'; // string | Fim do período, sobre a data de abertura. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília.
$status = 'status_example'; // string | Um estado exato. Com `status`, o `open` é ignorado.
$open = True; // bool | `true` traz só as que ainda correm: todo estado que não é `CLOSED` nem `CANCELLED`.
$type = 'type_example'; // string | Motivo alegado.
$analysis_result = 'analysis_result_example'; // string | Desfecho.
$sort_direction = 'sort_direction_example'; // string | O sentido da ordem pela data da lista: `desc` (padrão) do mais recente para o mais antigo, `asc` do mais antigo para o mais recente. O desempate é pelo identificador, no mesmo sentido.

try {
    $result = $apiInstance->getInfractions($limit, $cursor, $date_from, $date_to, $status, $open, $type, $analysis_result, $sort_direction);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InfractionsApi->getInfractions: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **limit** | **int**| Itens por página, de 1 a 100. | [optional] |
| **cursor** | **string**| &#x60;nextCursor&#x60; da página anterior. | [optional] |
| **date_from** | **string**| Início do período, sobre a data de abertura. ISO 8601 ou &#x60;AAAA-MM-DD&#x60;; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. | [optional] |
| **date_to** | **string**| Fim do período, sobre a data de abertura. ISO 8601 ou &#x60;AAAA-MM-DD&#x60;; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. | [optional] |
| **status** | **string**| Um estado exato. Com &#x60;status&#x60;, o &#x60;open&#x60; é ignorado. | [optional] |
| **open** | **bool**| &#x60;true&#x60; traz só as que ainda correm: todo estado que não é &#x60;CLOSED&#x60; nem &#x60;CANCELLED&#x60;. | [optional] |
| **type** | **string**| Motivo alegado. | [optional] |
| **analysis_result** | **string**| Desfecho. | [optional] |
| **sort_direction** | **string**| O sentido da ordem pela data da lista: &#x60;desc&#x60; (padrão) do mais recente para o mais antigo, &#x60;asc&#x60; do mais antigo para o mais recente. O desempate é pelo identificador, no mesmo sentido. | [optional] |

### Return type

[**\PayZu\Hub\Model\InfractionList**](../Model/InfractionList.md)

### Authorization

[BasicAuth](../../README.md#BasicAuth), [BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
