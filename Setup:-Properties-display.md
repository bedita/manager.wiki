Properties display can be set by `Properties` configuration in `config/app.php`.

Each key represents a module. I.e.:
```php
'Properties' => [
    'documents' => [
        // ...
    ],
    'events' => [
        // ...
    ],
    'images' => [
        // ...
    ],
],
```

Each module can have setup for `index`, `view`, `relations`, `filter`, `bulk`, `fastCreate`.

## index

'index' properties to display in index view (other than `id`, `status` and `modified`, always displayed if set). I.e.:

```php
'Properties' => [
    'documents' => [
        'index' => [
            'title',
            'description',
        ],
    ],
],
```

## view

### _keep

'_keep' is a special group of properties to keep and display even if not found in object. I.e.:

```php
'Properties' => [
    'users' => [
        'view' => [
            '_keep' => [
                'password',
                'confirm-password',
            ],
        ],
    ],
],
```
### core

Put in 'core' the properties you want to always be open on the top of the view of your module. I.e.:

```php
'Properties' => [
    'documents' => [
        'view' => [
            'core' => [
                'title',
                'description',
                'body',
            ],
        ],
    ],
],
```

### publish

'publish' is used to group fields publishing related. Fields will be in `publish-properties` area in the view. I.e.:

```php
'Properties' => [
    'documents' => [
        'view' => [
            'publish' => [
                'uname',
                'status',
                'publish_start',
                'publish_end',
            ],
        ],
    ],
],
```

### advanced

'advanced' fields can be set in this confit. You can also include a custom element from another plugin, i.e:

```php
'Properties' => [
    'documents' => [
        'view' => [
            'advanced' => [
                 // Use custom element in `MyPlugin` to display this group
                 '_element' => 'MyPlugin/advanced',
                 'extra_field',
            ],
        ],
    ],
],
```

### other

'other' remaining attributes

### custom

Custom name can be added as key, like 'my_group' or 'some_info' => a tab named `My Group` or `Some Info` will be generated inside any of the groups above an optional '_element' can define a custom view element for this group.


## relations

## filter

## bulk

## fastCreate