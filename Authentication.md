## Intro

Sebelum melakukan pemanggilan pada API Auto2000 LMS. Kita harus menukar Client ID dan Client Secret yang kita miliki
dengan Oauth Bearer Token.

## Manual Authentication

Untuk melakukannya kita bisa menggunakan `\Aggunawan\Auto2000LMS\Operations\Authentication::class` dengan
object `\Symfony\Contracts\HttpClient\HttpClientInterface::class` sebagai _constructor parameter_.

Kita tidak perlu lagi membuat class yang meng-_implement_
`\Symfony\Contracts\HttpClient\HttpClientInterface::class`.
Kita bisa menggunakan `\Symfony\Component\HttpClient\HttpClient` sebagai _HttpClient_.

Kita akan mengirim Client ID dan Client Secret sebagai `auth_basic` pada _Header Payload_.

```php
$baseUri = '';
$clientId = '';
$clientSecret = '';

$httpClient = \Symfony\Component\HttpClient\HttpClient\HttpClient::createForBaseUri($baseUri, [
    'auth_basic' => [
        $clientId, $clientSecret
    ]
]);

$authentication = new \Aggunawan\Auto2000LMS\Operations\Authentication($httpClient);
$token = $authentication->getToken();

echo "Token Type : {$token->getTokenType()}\n";
echo "Token : {$token->getAccessToken()}\n";
echo "Token Expires In : {$token->getExpiresIn()}\n";
echo "Token Scope : {$token->getScope()}\n";
```

Untuk selanjutnya kita bisa menggunakan token tersebut untuk melakukan API Call pada Auto2000 LMS System.

## Automatic Authentication

Untuk mempermudah membuat object _HttpClient_. Kita bisa menggunakan `\Aggunawan\Auto2000LMS\Objects\HttpClient` dengan
merefactor kode diatas.

```php
$httpClient = new \Aggunawan\Auto2000LMS\Objects\HttpClient(
    (new \Aggunawan\Auto2000LMS\Objects\Config())->setBaseUrl(''),
    (new \Aggunawan\Auto2000LMS\Objects\App())
        ->setClientId('')
        ->setClientSecret('')
);

$authenticatedHttpClient = $httpClient->getBearerClient();
```

Setelah kita mendapatkan _HttpClient_ yang sudah terauthentikasi. Kita bisa langsung menggunakanya untuk
operasi selanjutnya.

```php
$leadOperation = new \Aggunawan\Auto2000LMS\Operations\GeneralLead($authenticatedHttpClient);
$leadOperation->createLead(new \Aggunawan\Auto2000LMS\Objects\Lead());
```

Untuk operasi mengirim Leads bisa dilihat pada halaman [Send new Leads](https://github.com/aggunawan/auto2000-lms-sdk/wiki/Send-new-Leads).

Untuk dokumentasi lebih lengkap pada `\Aggunawan\Auto2000LMS\Objects\HttpClient` bisa dilihat pada halaman
[HttpClient](https://github.com/aggunawan/auto2000-lms-sdk/wiki/HttpClient).