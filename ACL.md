Usage:

```php
// Associate Consumers to an ACL.
kong()->plugin('traffic-acl')->create($identifier, $data);
// Retrieve ACLs by Consumer.
kong()->plugin('traffic-acl')->showAll($identifier);
// Retrieve Consumer by ID.
kong()->plugin('traffic-acl')->show($consumer, $identifier);
// Retrieve the Consumer associated with an ACL.
kong()->plugin('traffic-acl')->showById($consumer, $identifier);
// Upsert an ACL group name.
kong()->plugin('traffic-acl')->upsert($consumer, $identifier, $data);
// Update an ACL group by ID.
kong()->plugin('traffic-acl')->updateGroupName($consumer, $data);
// Delete an ACL group.
kong()->plugin('traffic-acl')->delete($identifier);
```

Reference: [ACL PLugion](https://docs.konghq.com/hub/kong-inc/acl)