Require the `cncal/alipay package` in your `composer.json` and update your dependencies:
```sh
$ composer require cncal/alipay
```

If 
Add the service provider to `providers` array and the facade to `aliases` array in your `config/app.php`:
```php
'providers' => [
    ...
    
    Cncal\Alipay\AlipayServiceProvider::class,
]

'aliases' => [
    ...
    
    'Alipay' => Cncal\Alipay\Facades\Alipay::class,
]
```

Publish the config file `config/alipay.php` and the log file `storage/logs/alipay.log` using this command:
```sh
$ php artisan vendor:publish --provider="Cncal\Alipay\AlipayServiceProvider"
```
