Setup your first app
================


Getting started with Base is simple. Base requires that you use a specific directory structure in order for the autoloader to work properly.

----------

Your project structure
--------------------------

Base requires that you put files in specific directories, so that its autoloader can find the right things in the right places.


Directory | Class suffix | Example
--------- | ------------ | -------
[controllers/](Controllers)  | `Controller` | `ExampleController`
enums/ | `Enum`, `Type` | `ExampleEnum`, `ExampleType`
layouts/ | `:layout` (prefix) | `:layout:example`
listeners/ | `Listener` | `ExampleListener`
[models/](Storage-and-models) | `Model` | `ExampleModel`
providers/ | `Provider` | `ExampleProvider`
[storage/](Storage-and-models) | `Store` | `ExampleStore`
traits/ | `Trait` | `ExampleTrait`
widgets/ | `:widget` (prefix) | `:widget:example`
workers/ | `Worker` | `ExampleWorker`





Composer
-------------

Simply include base in your `composer.json`:

```json
{
	"require": {
		"base/base": "dev/master"
	}
}
```

Transferring control to Base
---------------------------------

Make sure that your application index file (such as `index.php`) will initialise Base correctly. This usually requires three steps.

#### 1. URL rewriting
Make sure that your URLs will all rewrite to your index file. A typical example for an `.htaccess` file is this:

```
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^(.*)$ fcgi://heroku-fcgi/app/public/index.php/$1 [P,QSA,L]
``` 

#### 2. Prepare your route map
Make sure that you prepare a route map file. As an example, you an include a `route_map.php` file in your application's root directory. A route map is a simple array where your key is the route name and your value is the matching URL and controller.

An example route map file looks like the following:
```php
<?php
$map = [
  'home' => [
    'route' => '/',
    'controller' => 'Home',
  ],
  'login' => [
    'route' => '/login',
    'controller' => 'Login',
  ],
  'user_details' => [
    'route' => '/user/:user_id/details',
    'controller' => 'UserDetails',
  ],
];
```

Notice that `route` can contain parameters, which are prefixed by a colon (`:`). Route parameters will be available in your controller as `GET` parameters.

You can also specify optional parameters by surrounding your parameters by parenthesis.

```php
$map = [
  'optional_parameters' => [
    'route' => '/route/with(/:optional(/:parameter))
    'controller' => 'Example',
  ],
];
```

#### 3. Prepare your index file

In your application's public root, prepare a file (usually named `index.php`). Base usually runs with this configuration:

```php
<?hh
chdir(__DIR__);
chdir('../');

// Include your route map
require_once 'route_map.php';
require_once 'vendor/autoload.php';

// $map is global, included from route_map.php
$app = new ApiRunner($map);
$app->run();
```

**That's it!** you can now setup your [controllers](Controllers).