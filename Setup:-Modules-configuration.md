## Edit configuration

Modules configuration can be customized providing a `Modules` configuration in `config/app_local.php` (or in `config/projects/<projectName>.php` if you use multi project configuration).

You can also override it directly in your BEdita Manager, at `Admin -> Appearence` page, in json format.

Keys must be actual API endpoint names like `documents`, `users` or `folders`.
Modules order will follow key order of this configuration.
In case of core or plugin modules not directly served by ModulesController (generally modules not related to object types) a 'route' attribute can be specified for custom controller and action rules.

Array value may contain:

 - 'label' - module label to display, if not set `key` will be used
 - 'shortLabel' - short label, 3 character recommended
 - 'color' - primary color code
 - 'secondaryColor' - secondary color code
 - 'route' - (optional) custom route (named route or absolute/relative URL) used by plugin modules mainly
 - 'sort' - sort order to be used in index; use a field name prepending optionl `-` sign to indicate a descendant order, f.i. '-title' will sort by title in reverse alphabetical order (default is '-id')
 - 'icon' - icon code, f.i. `icon-article`, have a look in `webroot/css/be-icons-codes.css` for a complete list of codes

Example for php file:
```php
'Modules' => [
    'planets' => [
        'label' => 'Our Planets',
        'shortLabel' => 'pls',
        'color' => '#230637',
        'secondaryColor' => '#d95700',
        'route' => 'my-plugin::planets-list',
        'sort' => '-modified',
        'icon' => 'icon-cube',
    ],
],
```

Example for json (`Admin -> Appearence`):
```json
{
    "Modules": {
        "planets": {
            "label": "Our Planets",
            "shortLabel": "pls",
            "color": "#230637",
            "secondaryColor": "#d95700",
            "route": "my-plugin::planets-list",
            "sort": "-modified",
            "icon": "icon-cube"
        }
    }
}
```