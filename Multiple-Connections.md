## Running on Standalone

You need to copy the following codes and place it somewhere in your application and configure the `KONG_CONFIG` in your `.env` file to the location of the config file. 

```php
<?php 

return [
  'default' => 'kong',
  'connections' => [
    'kong' => [
      'base' => env('KONG_ADMIN_BASE'),
      'uri' => env('KONG_ADMIN_URI'),
      'apiKey' => env('KONG_API_KEY'),
      'keyName' => env('KONG_API_KEY_NAME')
    ],
  ]
];
```

## Running on Laravel / Lumen

You need to publish the configuration file first using the following command:

```bash
$ php artisan kong:publish
```

Once you have published the configuration, you may open up the `config/kong.php` configuration file. You may add multiple Kong Gateway instances configuration.

```php
<?php 

return [
  'default' => 'kong',
  'connections' => [
      'control-plane' => [
          'base' => env('KONG_CONTROL_PLANE_ADMIN_BASE'),
          'uri' => env('KONG_CONTROL_PLANE_ADMIN_URI'),
          'apiKey' => env('KONG_CONTROL_PLANE_API_KEY'),
          'keyName' => env('KONG_CONTROL_PLANE_API_KEY_NAME')
      ],
      'request-plane' => [
          'base' => env('KONG_REQUEST_PLANE_ADMIN_BASE'),
          'uri' => env('KONG_REQUEST_PLANE_ADMIN_URI'),
          'apiKey' => env('KONG_REQUEST_PLANE_API_KEY'),
          'keyName' => env('KONG_REQUEST_PLANE_API_KEY_NAME')
      ],
  ]
];
```

Calling to the particular connection as simple as provided the connection name, for instance:

```php
kong('control-plane')->consumer()...
kong('request-plane')->consumer()...
```