# PayZu\Hub\ChargesApi



All URIs are relative to https://api.hub.payzu.com.br/api/v1, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getPayment()**](ChargesApi.md#getPayment) | **GET** /transactions/payment/{paymentId} | Consultar cobrança |
| [**getPaymentReceipt()**](ChargesApi.md#getPaymentReceipt) | **GET** /transactions/payment/{paymentId}/receipt | Comprovante da cobrança |
| [**getPayments()**](ChargesApi.md#getPayments) | **GET** /transactions/payment | Listar cobranças |
| [**postPayment()**](ChargesApi.md#postPayment) | **POST** /transactions/payment | Criar cobrança Pix |
| [**postPaymentCancel()**](ChargesApi.md#postPaymentCancel) | **POST** /transactions/payment/{paymentId}/cancel | Cancelar uma cobrança pendente |
| [**postPaymentRefund()**](ChargesApi.md#postPaymentRefund) | **POST** /transactions/payment/{paymentId}/refund | Estornar cobrança |


## `getPayment()`

```php
getPayment($payment_id): \PayZu\Hub\Model\Payment
```

Consultar cobrança

Escopo: `PAYMENT_READ`.  Cobrança com o QR Code, o pagador e os estornos. Aceita o `id` da cobrança e o `paymentId` dos webhooks. Cobrança de outra conta responde o mesmo `404` de uma inexistente.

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


$apiInstance = new PayZu\Hub\Api\ChargesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$payment_id = P20261005113205K7Q2M9XB4TC127431; // string | Identificador da cobrança.

try {
    $result = $apiInstance->getPayment($payment_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ChargesApi->getPayment: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **payment_id** | **string**| Identificador da cobrança. | |

### Return type

[**\PayZu\Hub\Model\Payment**](../Model/Payment.md)

### Authorization

[BasicAuth](../../README.md#BasicAuth), [BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getPaymentReceipt()`

```php
getPaymentReceipt($payment_id): \PayZu\Hub\Model\Receipt
```

Comprovante da cobrança

Escopo: `PAYMENT_READ`.  PDF do comprovante, em base64. Só para cobrança `PAID` ou `REFUNDED`.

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


$apiInstance = new PayZu\Hub\Api\ChargesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$payment_id = P20261005113205K7Q2M9XB4TC127431; // string | Identificador da cobrança.

try {
    $result = $apiInstance->getPaymentReceipt($payment_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ChargesApi->getPaymentReceipt: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **payment_id** | **string**| Identificador da cobrança. | |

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

## `getPayments()`

```php
getPayments($limit, $cursor, $method, $status, $date_from, $date_to, $search, $external_ref, $end_to_end_id, $date_field, $sort_direction): \PayZu\Hub\Model\PaymentList
```

Listar cobranças

Escopo: `PAYMENT_READ`.  Cobranças da conta, da mais recente para a mais antiga, paginadas por cursor. `payerName` e `payerDocument` são o cliente informado na criação.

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


$apiInstance = new PayZu\Hub\Api\ChargesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$limit = 56; // int | Itens por página, de 1 a 100.
$cursor = 'cursor_example'; // string | `nextCursor` da página anterior.
$method = 'method_example'; // string | Meio de pagamento.
$status = 'status_example'; // string | Estado da cobrança.
$date_from = 'date_from_example'; // string | Início do período, sobre a data de criação. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília.
$date_to = 'date_to_example'; // string | Fim do período, sobre a data de criação. ISO 8601 ou `AAAA-MM-DD`; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília.
$search = 'search_example'; // string | Id, nome ou documento do cliente informado na criação. De 3 a 120 caracteres.
$external_ref = pedido-4821; // string | Sua referência, exata.
$end_to_end_id = 'end_to_end_id_example'; // string | Identificador end-to-end do Pix, exato.
$date_field = 'date_field_example'; // string | A data que o período (`dateFrom`/`dateTo`) e a ordem usam: `createdAt` (padrão), a criação da cobrança; ou `paidAt`, o pagamento. Com `paidAt` só vêm cobranças pagas, mesmo sem período: a que nunca foi paga não tem a data.
$sort_direction = 'sort_direction_example'; // string | O sentido da ordem pela data da lista: `desc` (padrão) do mais recente para o mais antigo, `asc` do mais antigo para o mais recente. O desempate é pelo identificador, no mesmo sentido.

try {
    $result = $apiInstance->getPayments($limit, $cursor, $method, $status, $date_from, $date_to, $search, $external_ref, $end_to_end_id, $date_field, $sort_direction);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ChargesApi->getPayments: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **limit** | **int**| Itens por página, de 1 a 100. | [optional] |
| **cursor** | **string**| &#x60;nextCursor&#x60; da página anterior. | [optional] |
| **method** | **string**| Meio de pagamento. | [optional] |
| **status** | **string**| Estado da cobrança. | [optional] |
| **date_from** | **string**| Início do período, sobre a data de criação. ISO 8601 ou &#x60;AAAA-MM-DD&#x60;; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. | [optional] |
| **date_to** | **string**| Fim do período, sobre a data de criação. ISO 8601 ou &#x60;AAAA-MM-DD&#x60;; data sem hora, ou instante exatamente à meia-noite UTC, vale o dia inteiro no horário de Brasília. | [optional] |
| **search** | **string**| Id, nome ou documento do cliente informado na criação. De 3 a 120 caracteres. | [optional] |
| **external_ref** | **string**| Sua referência, exata. | [optional] |
| **end_to_end_id** | **string**| Identificador end-to-end do Pix, exato. | [optional] |
| **date_field** | **string**| A data que o período (&#x60;dateFrom&#x60;/&#x60;dateTo&#x60;) e a ordem usam: &#x60;createdAt&#x60; (padrão), a criação da cobrança; ou &#x60;paidAt&#x60;, o pagamento. Com &#x60;paidAt&#x60; só vêm cobranças pagas, mesmo sem período: a que nunca foi paga não tem a data. | [optional] |
| **sort_direction** | **string**| O sentido da ordem pela data da lista: &#x60;desc&#x60; (padrão) do mais recente para o mais antigo, &#x60;asc&#x60; do mais antigo para o mais recente. O desempate é pelo identificador, no mesmo sentido. | [optional] |

### Return type

[**\PayZu\Hub\Model\PaymentList**](../Model/PaymentList.md)

### Authorization

[BasicAuth](../../README.md#BasicAuth), [BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `postPayment()`

```php
postPayment($create_payment, $idempotency_key): \PayZu\Hub\Model\Payment
```

Criar cobrança Pix

Escopo: `PAYMENT_WRITE`.  Cria uma cobrança e devolve o Pix copia e cola em `pix.qrCodeText`. A cobrança nasce `PENDING`; o saldo muda quando o pagamento é confirmado, e o aviso é o webhook `PAYMENT_PAID`. Cota: 60 por minuto por credencial e 120 por conta.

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


$apiInstance = new PayZu\Hub\Api\ChargesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_payment = {"amount":1500,"method":"PIX","description":"Pedido 4821","externalRef":"pedido-4821","customer":{"name":"Maria Souza","document":"52998224725","email":"maria.souza@exemplo.com","phone":"+5511999998888"},"metadata":{"pedido":"4821","canal":"checkout-web"}}; // \PayZu\Hub\Model\CreatePayment
$idempotency_key = 7c1e9a04-5b2d-4f86-a3c1-0d9e8f7a6b5c; // string | Opcional, de 1 a 255 caracteres ASCII visíveis, sem espaço. A mesma chave com o mesmo pedido devolve a cobrança que ela criou, com `200` e `Idempotent-Replayed: true`; com outro pedido, inclusive outro `externalRef`, a resposta é `409 PAYMENT_IDEMPOTENCY_KEY_REUSED`, com os campos diferentes em `details.fields`. `callbackUrl` fica fora da comparação. Convive com o `externalRef`: basta um dos dois. Vale por conta, sem expiração.

try {
    $result = $apiInstance->postPayment($create_payment, $idempotency_key);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ChargesApi->postPayment: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **create_payment** | [**\PayZu\Hub\Model\CreatePayment**](../Model/CreatePayment.md)|  | |
| **idempotency_key** | **string**| Opcional, de 1 a 255 caracteres ASCII visíveis, sem espaço. A mesma chave com o mesmo pedido devolve a cobrança que ela criou, com &#x60;200&#x60; e &#x60;Idempotent-Replayed: true&#x60;; com outro pedido, inclusive outro &#x60;externalRef&#x60;, a resposta é &#x60;409 PAYMENT_IDEMPOTENCY_KEY_REUSED&#x60;, com os campos diferentes em &#x60;details.fields&#x60;. &#x60;callbackUrl&#x60; fica fora da comparação. Convive com o &#x60;externalRef&#x60;: basta um dos dois. Vale por conta, sem expiração. | [optional] |

### Return type

[**\PayZu\Hub\Model\Payment**](../Model/Payment.md)

### Authorization

[BasicAuth](../../README.md#BasicAuth), [BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `postPaymentCancel()`

```php
postPaymentCancel($payment_id): \PayZu\Hub\Model\Payment
```

Cancelar uma cobrança pendente

Cancela uma cobrança Pix ainda pendente, encerrando o QR Code como `EXPIRED` com `canceledAt` preenchido.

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


$apiInstance = new PayZu\Hub\Api\ChargesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$payment_id = P20261005113205K7Q2M9XB4TC127431; // string | Identificador da cobrança.

try {
    $result = $apiInstance->postPaymentCancel($payment_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ChargesApi->postPaymentCancel: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **payment_id** | **string**| Identificador da cobrança. | |

### Return type

[**\PayZu\Hub\Model\Payment**](../Model/Payment.md)

### Authorization

[BasicAuth](../../README.md#BasicAuth), [BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `postPaymentRefund()`

```php
postPaymentRefund($payment_id, $idempotency_key, $create_refund): \PayZu\Hub\Model\PaymentRefunded
```

Estornar cobrança

Escopo: `REFUND`.  Devolve ao pagador. Sem corpo ou sem `amount`, devolve o que resta. Corpo que não é JSON válido responde `400` `SCHEMA_MALFORMED_BODY`, e campo diferente de `amount` responde `400` `SCHEMA_INVALID`. A tarifa de estorno é somada por cima. Um estorno de cada vez por cobrança; o desfecho chega pelos webhooks `REFUND_COMPLETED` ou `REFUND_FAILED`. Conta na cota do saque. Com `Idempotency-Key`, repetir o pedido depois de um `502` ou de um tempo esgotado devolve a mesma tentativa, sem uma segunda devolução.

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


$apiInstance = new PayZu\Hub\Api\ChargesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$payment_id = P20261005113205K7Q2M9XB4TC127431; // string | Identificador da cobrança.
$idempotency_key = 5f0c1d2e-8a7b-4c3d-9e1f-2a3b4c5d6e7f; // string | Valor único por pedido de devolução, de 1 a 255 caracteres ASCII visíveis, sem espaço. Repetir a chave com o mesmo pedido (a mesma cobrança e o mesmo `amount`, ou de novo sem `amount`) devolve a tentativa original no estado em que está, sem novo envio ao banco; com outro pedido, `409`. Vale por conta, sem expiração. Sem a chave, o pedido ainda é aceito, e a resposta traz `Deprecation` e `Sunset`; a partir de 1º de fevereiro de 2027, sem ela a resposta é `400 REFUND_MISSING_IDEMPOTENCY_KEY`. Se a operação da chave foi recusada, a repetição responde `409 REFUND_ALREADY_REFUSED`, e tentar de novo pede outra chave.
$create_refund = {"amount":1000}; // \PayZu\Hub\Model\CreateRefund

try {
    $result = $apiInstance->postPaymentRefund($payment_id, $idempotency_key, $create_refund);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ChargesApi->postPaymentRefund: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **payment_id** | **string**| Identificador da cobrança. | |
| **idempotency_key** | **string**| Valor único por pedido de devolução, de 1 a 255 caracteres ASCII visíveis, sem espaço. Repetir a chave com o mesmo pedido (a mesma cobrança e o mesmo &#x60;amount&#x60;, ou de novo sem &#x60;amount&#x60;) devolve a tentativa original no estado em que está, sem novo envio ao banco; com outro pedido, &#x60;409&#x60;. Vale por conta, sem expiração. Sem a chave, o pedido ainda é aceito, e a resposta traz &#x60;Deprecation&#x60; e &#x60;Sunset&#x60;; a partir de 1º de fevereiro de 2027, sem ela a resposta é &#x60;400 REFUND_MISSING_IDEMPOTENCY_KEY&#x60;. Se a operação da chave foi recusada, a repetição responde &#x60;409 REFUND_ALREADY_REFUSED&#x60;, e tentar de novo pede outra chave. | [optional] |
| **create_refund** | [**\PayZu\Hub\Model\CreateRefund**](../Model/CreateRefund.md)|  | [optional] |

### Return type

[**\PayZu\Hub\Model\PaymentRefunded**](../Model/PaymentRefunded.md)

### Authorization

[BasicAuth](../../README.md#BasicAuth), [BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
