# PayZu\Hub\PixKeysApi



All URIs are relative to https://api.hub.payzu.com.br/api/v1, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**deletePixKey()**](PixKeysApi.md#deletePixKey) | **DELETE** /transactions/pix-keys/{pixKeyId} | Apagar chave Pix |
| [**getPixKeys()**](PixKeysApi.md#getPixKeys) | **GET** /transactions/pix-keys | Listar chaves Pix |
| [**postPixKey()**](PixKeysApi.md#postPixKey) | **POST** /transactions/pix-keys | Criar chave Pix |
| [**putPixKeyDefault()**](PixKeysApi.md#putPixKeyDefault) | **PUT** /transactions/pix-keys/{pixKeyId}/default | Definir chave padrão |


## `deletePixKey()`

```php
deletePixKey($pix_key_id)
```

Apagar chave Pix

Escopo: `PIX_KEY_WRITE`.  Remove a chave da conta e do DICT. A chave padrão não pode ser apagada. Apagar de novo uma chave já apagada responde `404`.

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


$apiInstance = new PayZu\Hub\Api\PixKeysApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$pix_key_id = cmu5k2x0a000301s6ab12cd34; // string | Identificador da chave (`id`), não o valor dela.

try {
    $apiInstance->deletePixKey($pix_key_id);
} catch (Exception $e) {
    echo 'Exception when calling PixKeysApi->deletePixKey: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **pix_key_id** | **string**| Identificador da chave (&#x60;id&#x60;), não o valor dela. | |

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

## `getPixKeys()`

```php
getPixKeys(): \PayZu\Hub\Model\PixKey[]
```

Listar chaves Pix

Escopo: `PIX_KEY_READ`.  Chaves da conta: a padrão primeiro e, entre as outras, da mais antiga para a mais nova.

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


$apiInstance = new PayZu\Hub\Api\PixKeysApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getPixKeys();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PixKeysApi->getPixKeys: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\PayZu\Hub\Model\PixKey[]**](../Model/PixKey.md)

### Authorization

[BasicAuth](../../README.md#BasicAuth), [BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `postPixKey()`

```php
postPixKey($create_pix_key): \PayZu\Hub\Model\PixKey
```

Criar chave Pix

Escopo: `PIX_KEY_WRITE`.  Registra uma chave na conta, já ativa no banco parceiro. A primeira chave da conta nasce padrão. O banco parceiro cria `EVP` e `CNPJ`; a de `CPF` depende do banco parceiro da conta.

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


$apiInstance = new PayZu\Hub\Api\PixKeysApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_pix_key = {"type":"EVP"}; // \PayZu\Hub\Model\CreatePixKey

try {
    $result = $apiInstance->postPixKey($create_pix_key);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PixKeysApi->postPixKey: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **create_pix_key** | [**\PayZu\Hub\Model\CreatePixKey**](../Model/CreatePixKey.md)|  | |

### Return type

[**\PayZu\Hub\Model\PixKey**](../Model/PixKey.md)

### Authorization

[BasicAuth](../../README.md#BasicAuth), [BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `putPixKeyDefault()`

```php
putPixKeyDefault($pix_key_id)
```

Definir chave padrão

Escopo: `PIX_KEY_WRITE`.  Define a chave padrão da conta, que recebe cobrança e transferência. A troca vale também no banco parceiro. Responde `204`, sem corpo.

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


$apiInstance = new PayZu\Hub\Api\PixKeysApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$pix_key_id = cmu5k2x0a000301s6ab12cd34; // string | Identificador da chave (`id`), não o valor dela.

try {
    $apiInstance->putPixKeyDefault($pix_key_id);
} catch (Exception $e) {
    echo 'Exception when calling PixKeysApi->putPixKeyDefault: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **pix_key_id** | **string**| Identificador da chave (&#x60;id&#x60;), não o valor dela. | |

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
