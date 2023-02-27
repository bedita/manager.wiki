## Edit configuration

Thumbs settings can be set by `Thumbs` configuration in `config/app_local.php` (or in `config/projects/<projectName>.php` if you use multi project configuration).

I.e.:
```php
'Thumbs' => [
    // Query parameters used for calling API to generate the thumbnail
    'queryParams' => ['preset' => 'default'],
    // Object types for which to call API to generate the thumbnails
    'objectTypes' => ['images', 'videos'],
],
```