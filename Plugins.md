### Configuration

Kong Gateway Plugins are configured in `config/kong.php` on `plugins` key. Alias name used to call the plugin. Any additional methods are subject to each plugin APIs.

### Enable Plugin

```php
// Enable Plugin for Service
kong()->plugin($key)->enableForService($service, $name, $data);

// Enable Plugin for Route
kong()->plugin($key)->enableForRoute($route, $name, $data);

// Enable Plugin for Consumer
kong()->plugin($key)->enableForConsumer($consumer, $name, $data);

// Enable Plugin Globally
kong()->plugin($key)->enableForGlobal($data);
```

Where `$key` is defined in `config/kong.php` in [`plugins`](https://github.com/nasrulhazim/kong-gateway-php-client/blob/19bf74914e360dec99ab974f7b0c203d9ff98182/config/kong.php#L16) key.

Please refer to Kong Admin API documents for `$name` and `$data` based on plugin you want to enable.

### Usage in Codes

You can use plugins published in [Kong Hub](https://docs.konghq.com/hub/) and listed below to utilise the plugin APIs.

* [Proxy Cache](https://docs.konghq.com/hub/kong-inc/proxy-cache/)


