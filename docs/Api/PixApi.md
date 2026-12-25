# PayZu\Hub\PixApi



All URIs are relative to https://api.hub.payzu.com.br/api/v1, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**postPixDecode()**](PixApi.md#postPixDecode) | **POST** /transactions/pix/decode | Ler Pix copia e cola |
| [**postPixDestination()**](PixApi.md#postPixDestination) | **POST** /transactions/pix/destination | Consultar destinatário |
| [**postPixQrPayment()**](PixApi.md#postPixQrPayment) | **POST** /transactions/pix/qr-payments | Pagar Pix copia e cola |


## `postPixDecode()`

```php
postPixDecode($decode_qr_code): \PayZu\Hub\Model\DecodedQrCode
```

Ler Pix copia e cola

Escopo: `PIX_DICT_READ`.  Lê o código sem consultar o banco: não gasta cota, não diz quem é o titular e não paga nada. Código dinâmico traz só a `url`.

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


$apiInstance = new PayZu\Hub\Api\PixApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$decode_qr_code = {"brCode":"00020126400014br.gov.bcb.pix0118fulano@exemplo.com520400005303986540525.005802BR5913FULANO DE TAL6009SAO PAULO62140510PEDIDO482163048572"}; // \PayZu\Hub\Model\DecodeQrCode

try {
    $result = $apiInstance->postPixDecode($decode_qr_code);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PixApi->postPixDecode: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **decode_qr_code** | [**\PayZu\Hub\Model\DecodeQrCode**](../Model/DecodeQrCode.md)|  | |

### Return type

[**\PayZu\Hub\Model\DecodedQrCode**](../Model/DecodedQrCode.md)

### Authorization

[BasicAuth](../../README.md#BasicAuth), [BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `postPixDestination()`

```php
postPixDestination($pix_destination_request): \PayZu\Hub\Model\PixDestination
```

Consultar destinatário

Escopo: `PIX_DICT_READ`.  Diz quem recebe antes de pagar: o titular e a instituição de uma chave Pix ou de um Pix copia e cola. Cota: 30 consultas por minuto por conta.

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


$apiInstance = new PayZu\Hub\Api\PixApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$pix_destination_request = {"pixKey":"52998224725","pixKeyType":"CPF"}; // \PayZu\Hub\Model\PixDestinationRequest

try {
    $result = $apiInstance->postPixDestination($pix_destination_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PixApi->postPixDestination: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **pix_destination_request** | [**\PayZu\Hub\Model\PixDestinationRequest**](../Model/PixDestinationRequest.md)|  | |

### Return type

[**\PayZu\Hub\Model\PixDestination**](../Model/PixDestination.md)

### Authorization

[BasicAuth](../../README.md#BasicAuth), [BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `postPixQrPayment()`

```php
postPixQrPayment($pay_qr_code, $idempotency_key): \PayZu\Hub\Model\Withdraw
```

Pagar Pix copia e cola

Escopo: `WITHDRAW`.  Paga um Pix copia e cola, estático ou dinâmico. É um saque: mesma resposta, mesmos limites, teto diário e cota, com a tarifa de pagamento de QR Code (`externalPayment` em limites). A `Idempotency-Key` também compara o código pago; em código dinâmico, o código é resolvido antes de conferir a repetição. A chave de destino vem mascarada. O acompanhamento é pelos webhooks `WITHDRAW_*` e pela consulta de saque, com `operation: EXTERNAL_PAYMENT`.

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


$apiInstance = new PayZu\Hub\Api\PixApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$pay_qr_code = {"brCode":"00020126400014br.gov.bcb.pix0118fulano@exemplo.com520400005303986540525.005802BR5913FULANO DE TAL6009SAO PAULO62140510PEDIDO482163048572","comment":"Pedido 4821","externalRef":"pedido-4821"}; // \PayZu\Hub\Model\PayQrCode
$idempotency_key = 5f0c1d2e-8a7b-4c3d-9e1f-2a3b4c5d6e7f; // string | Valor único por operação, de 1 a 255 caracteres ASCII visíveis, sem espaço. Repetir a chave com o mesmo código e o mesmo valor retorna a operação original; com outro código ou valor, `409`. `comment`, `callbackUrl`, `externalRef` e `metadata` ficam fora da comparação. Vale por conta, sem expiração. Sem a chave, o pedido ainda é aceito, e a resposta traz `Deprecation` e `Sunset`; a partir de 1º de fevereiro de 2027, sem ela a resposta é `400 WITHDRAW_MISSING_IDEMPOTENCY_KEY`. Se a operação da chave foi recusada, a repetição responde `409 WITHDRAW_ALREADY_REFUSED`, e tentar de novo pede outra chave.

try {
    $result = $apiInstance->postPixQrPayment($pay_qr_code, $idempotency_key);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PixApi->postPixQrPayment: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **pay_qr_code** | [**\PayZu\Hub\Model\PayQrCode**](../Model/PayQrCode.md)|  | |
| **idempotency_key** | **string**| Valor único por operação, de 1 a 255 caracteres ASCII visíveis, sem espaço. Repetir a chave com o mesmo código e o mesmo valor retorna a operação original; com outro código ou valor, &#x60;409&#x60;. &#x60;comment&#x60;, &#x60;callbackUrl&#x60;, &#x60;externalRef&#x60; e &#x60;metadata&#x60; ficam fora da comparação. Vale por conta, sem expiração. Sem a chave, o pedido ainda é aceito, e a resposta traz &#x60;Deprecation&#x60; e &#x60;Sunset&#x60;; a partir de 1º de fevereiro de 2027, sem ela a resposta é &#x60;400 WITHDRAW_MISSING_IDEMPOTENCY_KEY&#x60;. Se a operação da chave foi recusada, a repetição responde &#x60;409 WITHDRAW_ALREADY_REFUSED&#x60;, e tentar de novo pede outra chave. | [optional] |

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
