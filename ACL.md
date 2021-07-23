Usage:

```php
kong()->plugin('traffic-acl')->create($identifier, $data);
kong()->plugin('traffic-acl')->showAll($identifier);
kong()->plugin('traffic-acl')->show($consumer, $identifier);
kong()->plugin('traffic-acl')->showById($consumer, $identifier);
kong()->plugin('traffic-acl')->upsert($consumer, $identifier, $data);
kong()->plugin('traffic-acl')->updateGroupName($consumer, $data);
kong()->plugin('traffic-acl')->delete($identifier);
```

Reference: [ACL PLugion](https://docs.konghq.com/hub/kong-inc/acl)