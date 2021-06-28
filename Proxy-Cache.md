Available methods:

```php
// Show cache by plugin id
kong()->plugin('proxy-cache')->showByPlugin($plugin, $identifier);
// purge all caches
kong()->plugin('proxy-cache')->purge();
```

Reference: [Proxy Cache](https://docs.konghq.com/hub/kong-inc/proxy-cache/)