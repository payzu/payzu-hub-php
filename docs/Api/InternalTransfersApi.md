# PayZu\Hub\InternalTransfersApi



All URIs are relative to https://api.hub.payzu.com.br/api/v1, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getInternalTransfer()**](InternalTransfersApi.md#getInternalTransfer) | **GET** /transactions/internal-transfer/{transferId} | Consultar transferência |
| [**getInternalTransferReceipt()**](InternalTransfersApi.md#getInternalTransferReceipt) | **GET** /transactions/internal-transfer/{transferId}/receipt | Comprovante da transferência |
| [**getInternalTransfers()**](InternalTransfersApi.md#getInternalTransfers) | **GET** /transactions/internal-transfer | Listar transferências |
| [**postInternalTransfer()**](InternalTransfersApi.md#postInternalTransfer) | **POST** /transactions/internal-transfer | Transferir para outra conta PayZu |


## `getInternalTransfer()`

```php
getInternalTransfer($transfer_id): \PayZu\Hub\Model\InternalTransfer
```

Consultar transferência

Escopo: `INTERNAL_TRANSFER_READ`.  Transferência enviada ou recebida. Aceita o `id` da transferência e o `transferId` dos webhooks. A recebida que não está `CONFIRMED` responde `404`.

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


$apiInstance = new PayZu\Hub\Api\InternalTransfersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$transfer_id = P20261005120244L9G3VH6KMAC127431; // string | Identificador da transferência.

try {
    $result = $apiInstance->getInternalTransfer($transfer_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InternalTransfersApi->getInternalTransfer: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **transfer_id** | **string**| Identificador da transferência. | |

### Return type

[**\PayZu\Hub\Model\InternalTransfer**](../Model/InternalTransfer.md)

### Authorization

[BasicAuth](../../README.md#BasicAuth), [BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getInternalTransferReceipt()`

```php
getInternalTransferReceipt($transfer_id): \PayZu\Hub\Model\Receipt
```

Comprovante da transferência

Escopo: `INTERNAL_TRANSFER_READ`.  PDF do comprovante, em base64. Só para transferência `CONFIRMED`. Não é comprovante de Pix e não tem end-to-end. Para quem recebeu, a que não está `CONFIRMED` responde `404`.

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


$apiInstance = new PayZu\Hub\Api\InternalTransfersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$transfer_id = P20261005120244L9G3VH6KMAC127431; // string | Identificador da transferência.

try {
    $result = $apiInstance->getInternalTransferReceipt($transfer_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InternalTransfersApi->getInternalTransferReceipt: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **transfer_id** | **string**| Identificador da transferência. | |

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

## `getInternalTransfers()`

```php
getInternalTransfers($limit, $cursor, $status, $side, $date_from, $date_to, $end_to_end_id, $sort_direction, $date_field): \PayZu\Hub\Model\InternalTransferList
```

Listar transferências

Escopo: `INTERNAL_TRANSFER_READ`.  Transferências enviadas e recebidas pela conta, da mais recente para a mais antiga, paginadas por cursor. As recebidas só aparecem quando `CONFIRMED`, com qualquer filtro.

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


$apiInstance = new PayZu\Hub\Api\InternalTransfersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$limit = 56; // int | Itens por página, de 1 a 100.
$cursor = 'cursor_example'; // string | `nextCursor` da página anterior.
$status = 'status_example'; // string | Estado da transferência.
$side = 'side_example'; // string | Só um lado: `SENT` ou `RECEIVED`. Sem ele, vêm os dois.
$date_from = 'date_from_example'; // string | Início do período, sobre a data de criação. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília.
$date_to = 'date_to_example'; // string | Fim do período, sobre a data de criação. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília.
$end_to_end_id = 'end_to_end_id_example'; // string | Identificador end-to-end do Pix, exato.
$sort_direction = 'sort_direction_example'; // string | O sentido da ordem pela data da lista: `desc` (padrão) do mais recente para o mais antigo, `asc` do mais antigo para o mais recente. O desempate é pelo identificador, no mesmo sentido.
$date_field = 'date_field_example'; // string | A data que o período (`dateFrom`/`dateTo`) e a ordem usam: `createdAt` (padrão), o pedido; ou `confirmedAt`, a confirmação. Com `confirmedAt` só vêm transferências confirmadas, mesmo sem período: a que não confirmou não tem a data.

try {
    $result = $apiInstance->getInternalTransfers($limit, $cursor, $status, $side, $date_from, $date_to, $end_to_end_id, $sort_direction, $date_field);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InternalTransfersApi->getInternalTransfers: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **limit** | **int**| Itens por página, de 1 a 100. | [optional] |
| **cursor** | **string**| &#x60;nextCursor&#x60; da página anterior. | [optional] |
| **status** | **string**| Estado da transferência. | [optional] |
| **side** | **string**| Só um lado: &#x60;SENT&#x60; ou &#x60;RECEIVED&#x60;. Sem ele, vêm os dois. | [optional] |
| **date_from** | **string**| Início do período, sobre a data de criação. ISO 8601 ou &#x60;AAAA-MM-DD&#x60;; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. | [optional] |
| **date_to** | **string**| Fim do período, sobre a data de criação. ISO 8601 ou &#x60;AAAA-MM-DD&#x60;; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. | [optional] |
| **end_to_end_id** | **string**| Identificador end-to-end do Pix, exato. | [optional] |
| **sort_direction** | **string**| O sentido da ordem pela data da lista: &#x60;desc&#x60; (padrão) do mais recente para o mais antigo, &#x60;asc&#x60; do mais antigo para o mais recente. O desempate é pelo identificador, no mesmo sentido. | [optional] |
| **date_field** | **string**| A data que o período (&#x60;dateFrom&#x60;/&#x60;dateTo&#x60;) e a ordem usam: &#x60;createdAt&#x60; (padrão), o pedido; ou &#x60;confirmedAt&#x60;, a confirmação. Com &#x60;confirmedAt&#x60; só vêm transferências confirmadas, mesmo sem período: a que não confirmou não tem a data. | [optional] |

### Return type

[**\PayZu\Hub\Model\InternalTransferList**](../Model/InternalTransferList.md)

### Authorization

[BasicAuth](../../README.md#BasicAuth), [BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `postInternalTransfer()`

```php
postInternalTransfer($create_internal_transfer, $idempotency_key): \PayZu\Hub\Model\InternalTransfer
```

Transferir para outra conta PayZu

Escopo: `INTERNAL_TRANSFER`.  Move saldo para outra conta PayZu, informada pela agência e pelo número, sem passar pelo Pix. É síncrona: `CONFIRMED` na resposta é dinheiro entregue. A tarifa é somada por cima. Num `502` sem resposta do banco parceiro, ou com recusa temporária, a transferência fica `REQUESTED` e só a mesma `Idempotency-Key` devolve a original; recusa definitiva deixa a transferência `FAILED`. Cota: 5 por minuto por credencial e 10 por conta.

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


$apiInstance = new PayZu\Hub\Api\InternalTransfersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_internal_transfer = {"amount":10000,"destinationAccount":{"branch":"0001","number":"998812"},"comment":"Repasse do mês","externalRef":"repasse-outubro"}; // \PayZu\Hub\Model\CreateInternalTransfer
$idempotency_key = a4b8c2d6-1e3f-4a5b-9c7d-6e8f0a1b2c3d; // string | Valor único por operação, de 1 a 255 caracteres ASCII visíveis, sem espaço. Repetir a chave com o mesmo valor e destino retorna a operação original; com outro valor ou destino, `409`. `comment`, `callbackUrl`, `externalRef` e `metadata` ficam fora da comparação. Vale por conta, sem expiração. Sem a chave, o pedido ainda é aceito, e a resposta traz `Deprecation` e `Sunset`; a partir de 1º de fevereiro de 2027, sem ela a resposta é `400 TRANSFER_MISSING_IDEMPOTENCY_KEY`. Se a operação da chave foi recusada, a repetição responde `409 TRANSFER_ALREADY_REFUSED`, e tentar de novo pede outra chave.

try {
    $result = $apiInstance->postInternalTransfer($create_internal_transfer, $idempotency_key);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InternalTransfersApi->postInternalTransfer: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **create_internal_transfer** | [**\PayZu\Hub\Model\CreateInternalTransfer**](../Model/CreateInternalTransfer.md)|  | |
| **idempotency_key** | **string**| Valor único por operação, de 1 a 255 caracteres ASCII visíveis, sem espaço. Repetir a chave com o mesmo valor e destino retorna a operação original; com outro valor ou destino, &#x60;409&#x60;. &#x60;comment&#x60;, &#x60;callbackUrl&#x60;, &#x60;externalRef&#x60; e &#x60;metadata&#x60; ficam fora da comparação. Vale por conta, sem expiração. Sem a chave, o pedido ainda é aceito, e a resposta traz &#x60;Deprecation&#x60; e &#x60;Sunset&#x60;; a partir de 1º de fevereiro de 2027, sem ela a resposta é &#x60;400 TRANSFER_MISSING_IDEMPOTENCY_KEY&#x60;. Se a operação da chave foi recusada, a repetição responde &#x60;409 TRANSFER_ALREADY_REFUSED&#x60;, e tentar de novo pede outra chave. | [optional] |

### Return type

[**\PayZu\Hub\Model\InternalTransfer**](../Model/InternalTransfer.md)

### Authorization

[BasicAuth](../../README.md#BasicAuth), [BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
