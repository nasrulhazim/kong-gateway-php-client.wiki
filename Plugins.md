### Configuration

Kong Gateway Plugins are configured in `config/kong.php` on `plugins` key. Alias name used to call the plugin. Any additional methods are subject to each plugin APIs.

### Enable Plugin

```php
// Enable Plugin for Service
kong()->plugin()->enableForService($service, $name, $data);

// Enable Plugin for Route
kong()->plugin()->enableForRoute($route, $name, $data);

// Enable Plugin for Consumer
kong()->plugin()->enableForConsumer($consumer, $name, $data);

// Enable Plugin Globally
kong()->plugin()->enableForGlobal($data);
```

Please refer to Kong Admin API documents for `$name` and `$data` based on plugin you want to enable.

### Usage in Codes

You can use plugins published in [Kong Hub](https://docs.konghq.com/hub/) and listed below to utilise the plugin APIs.

* [Proxy Cache](https://docs.konghq.com/hub/kong-inc/proxy-cache/)


