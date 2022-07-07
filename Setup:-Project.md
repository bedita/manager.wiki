## Edit configuration

Project data can be set by editing `Project` configuration in `config/app_local.php` (or in `config/projects/<projectName>.php` if you use multi project configuration).

You can also override it directly in your BEdita Manager, at `Admin -> Appearence` page.

I.e.:
```php
'Project' => [
    'name' => 'Gustavo BEdita Manager',
],
```