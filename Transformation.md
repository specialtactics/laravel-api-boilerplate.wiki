# Case Type
One of the features of this boilerplate is to allow for configuring which case type you would like in your responses. Currently the options "camel-case" and "snake-case" are supported.

## Change through config
You can change this setting in your config/api.php file, the setting is under the name "formatsOptions.caseType".

## Change through request headers
This boilerplate also accepts a special header named "X-Accept-Case-Type", which will override any configuration (as specified above) and allow the request caller to specify the case type they would prefer. This is especially useful if you have multiple API consumers, and they have different preferences for case type.

PHP Guzzle Example:
```php
$api->get('http://your-api.com/resource', [
    'headers'         => ['X-Accept-Case-Type' => 'snake-case'],
]);
```