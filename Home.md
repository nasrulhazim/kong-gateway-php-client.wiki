## Configuration

Please make sure you have configured Kong Gateway Admin API, with Key Authentication.

## Usage

Calling Kong Gateway can be simply using `kong()` helper. This will return `\KongGateway\KongGateway` instance.

**Please refer to [Kong Gateway Admin API](https://docs.konghq.com/gateway-oss/2.4.x/admin-api/) for all the request body need to be set when before send the request to the Kong Gateway Admin API**

To create a consumer for instance, it can be simply call by the following syntax:


```php
kong()->consumer()->store([
   'name' => 'my-mobile-application',
   'tag' => 'mobile'
]);
```

To create a service:

```php
kong()->service()->store([
   'name' => 'my-mobile-application',
   'tag' => 'mobile'
]);
```

The rest of the `kong()` methods available to be use to interact with Kong Gateway Admin API:

```
kong()->consumer()...
kong()->service()...
kong()->route()...
kong()->plugin()...
kong()->tag()...
kong()->information()...
kong()->status()...
kong()->upstream()...
kong()->certificate()...
kong()->caCertificate()...
kong()->sni()...
```

Each of Admin API have the following method:

```php

kong()->consumer()->index(); // get list of consumers
kong()->consumer()->show($identifier); // get consumer details
kong()->consumer()->store($$data); // store consumer details
kong()->consumer()->update($identifier, $data); // update consumer details
kong()->consumer()->delete($identifier); // delete a consumer
```

But exceptions on following Admin API, which have different method being disabled / added:

1. `kong()->tag()` only have `index()` and `show($identifier)` method.
2. `kong()->status()` and `kong()->information()` only have `index()` method.
3. `kong()->upstream()` have additional `health($identifier)` method.
4. `kong()->target()`
    - have to set `setIdentifer($identifier)` first before use any of other method.
    - have additional `setTargetAddressHealthy($targetOrId, $address)`, `setTargetAddressUnhealthy($targetOrId, $address)`, `setTargetHealthy($targetOrId)`, `setTargetUnhealthy($targetOrId)` method.


## Multiple Connections (WIP)

You can define multiple connections in the configuration file.

```php
kong('control-plane')->...
kong('data-plane')->...
```

### TODO

Document about Association with specific Service, Route, Plugin and Certificate for the given Admin API.
