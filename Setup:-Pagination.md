## Edit configuration

`Pagination` configuration provides customization for pagination in BEdita Manager index pages for modules.
For now you can set available page size on modules view index (the drop down "Page Size" in pagination section, in modules view index).

You can set `Pagination` in `config/app_local.php` (or in `config/projects/<projectName>.php` if you use multi project configuration).

You can also override it directly in your BEdita Manager, at `Admin -> Appearence` page, in json format.

Example for php file:
```php
'Pagination' => [
    'sizeAvailable' => [10, 20, 50, 100],
],
```

Example for json (`Admin -> Appearence`):
```json
{
    "Pagination": {
        "sizeAvailable": [10, 20, 50, 100]
    }
}
```