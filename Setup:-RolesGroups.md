## Edit configuration

You can organize the roles in groups by settings `RolesGroups` configuration in `config/app_local.php` (or in `config/projects/<projectName>.php` if you use multi project configuration).

I.e.:
```php
'RolesGroups' => [
    'BEdita Manager' => ['admin', 'manager', 'guest'],
    'Website' => ['customer'],
],
```

In user view, roles will be displyed in groups as set in `RolesGroups`.