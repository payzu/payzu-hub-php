# PayZu Conta Hub para PHP

SDK oficial da API PayZu Conta Hub: cobranças e saques Pix, chaves, transferências, extrato, infrações e webhooks.

IA: leia o [AGENTS.md](https://github.com/payzu/payzu-hub-php/blob/main/AGENTS.md).

## Instalação

```bash
composer require payzu/hub
```

PHP 8.1 ou superior.

## Primeira chamada

```php
<?php

require 'vendor/autoload.php';

use PayZu\Hub\Api\ChargesApi;
use PayZu\Hub\Configuration;
use PayZu\Hub\Model\CreatePayment;
use PayZu\Hub\Model\CreatePaymentCustomer;

$configuration = Configuration::getDefaultConfiguration()
    ->setHost('https://api.hub.payzu.com.br/api/v1')
    ->setAccessToken(getenv('PAYZU_TOKEN'));

$payment = (new ChargesApi(config: $configuration))->postPayment(
    idempotency_key: 'pedido-1234',
    create_payment: new CreatePayment([
        'amount' => 1500,
        'method' => 'PIX',
        'external_ref' => 'pedido-1234',
        'customer' => new CreatePaymentCustomer(['name' => 'Maria Silva', 'document' => '52998224725']),
    ]),
);

echo $payment->getId(), ' ', $payment->getPix()->getQrCodeText(), PHP_EOL;
```

Valores são inteiros em centavos: `9990` é R$ 99,90.

## Ambientes

| Ambiente | Endereço |
|---|---|
| Produção | `https://api.hub.payzu.com.br/api/v1` |

Não há ambiente de teste: toda chamada age na conta de verdade.

## Erros

```php
try {
    // chamada
} catch (\PayZu\Hub\ApiException $error) {
    $body = json_decode($error->getResponseBody());
    echo $error->getCode(), ' ', $body->code, PHP_EOL;
}
```

Decida pelo código, que não muda, e não pela mensagem.

## Classes

`AuthenticationApi`, `ChargesApi`, `WithdrawalsApi`, `PixApi`, `PixKeysApi`, `InternalTransfersApi`, `DepositsApi`, `AccountApi`, `InfractionsApi`, `WebhooksApi`, `StatusApi`.

As operações e os campos de cada uma estão em [docs](https://github.com/payzu/payzu-hub-php/tree/main/docs).

## Documentação

[docs.payzu.com.br](https://docs.payzu.com.br)

## Licença

MIT
