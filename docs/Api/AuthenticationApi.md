# PayZu\Hub\AuthenticationApi



All URIs are relative to https://api.hub.payzu.com.br/api/v1, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**postOauthToken()**](AuthenticationApi.md#postOauthToken) | **POST** /oauth/token | Obter token de acesso |


## `postOauthToken()`

```php
postOauthToken($o_auth_token_request): \PayZu\Hub\Model\OAuthToken
```

Obter token de acesso

Troca `client_id` e `client_secret` por um token de 15 minutos. A credencial vai no header `Authorization: Basic` ou no corpo, em `application/x-www-form-urlencoded` ou JSON. A rota limita as trocas por `client_id` e IP. A lista de IPs da credencial vale aqui também.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure HTTP basic authorization: BasicAuth
$config = PayZu\Hub\Configuration::getDefaultConfiguration()
              ->setUsername('YOUR_USERNAME')
              ->setPassword('YOUR_PASSWORD');


$apiInstance = new PayZu\Hub\Api\AuthenticationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$o_auth_token_request = {"grant_type":"client_credentials"}; // \PayZu\Hub\Model\OAuthTokenRequest

try {
    $result = $apiInstance->postOauthToken($o_auth_token_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AuthenticationApi->postOauthToken: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **o_auth_token_request** | [**\PayZu\Hub\Model\OAuthTokenRequest**](../Model/OAuthTokenRequest.md)|  | |

### Return type

[**\PayZu\Hub\Model\OAuthToken**](../Model/OAuthToken.md)

### Authorization

[BasicAuth](../../README.md#BasicAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
