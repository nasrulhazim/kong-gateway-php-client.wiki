You can use plugins published in [Kong Hub](https://docs.konghq.com/hub/) and listed below to utilise the plugin APIs.

* [Proxy Cache](https://docs.konghq.com/hub/kong-inc/proxy-cache/)

To use the plugin, simply call:

```php
kong()->plugin('proxy-cache')->purge();
```

The `proxy-cache` is defined in `config/kong.php`.

All plugin methods are subject to the plugin APIs.

