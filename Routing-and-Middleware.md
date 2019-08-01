# Description  
`ZXC_PHP` support `PSR-7 HTTP` message implementation.  

All routes for `ZXC_PHP` must be defined in config file `ZXC/Router/routes`. 
Route item is associative array with two keys `before` and `route`.  

`before` `{ array | callable }` - this key allows you set you middleware for route.  
`route` `{ string }` - this key allows you set route params.  

Every route handler accept two required arguments `ServerRequestInterface $request`, `ResponseInterface $response`, `$params` 
third arguments is optional and isset named parameters from URI.  
 
Route handler must return `ResponseInterface $response` object.
```php
public function hello(ServerRequest $request, Response $response)
{
    $response->write('Hello');
    return $response;
}
```

`route` has three sections with separator `|` first and second is required third is optional.   

First section is `HTTP METHOD` second is `URI PATH` third is Class and method `Class:methodName` separated with `:` separator.

Example   
`GET|/|Class:getIndex` - for `/` path by the `GET` method  ZXC_PHP will create instance of `Class` and call method `methodName`.  
`POST|/fetch/private/data|Class:fetchPrivateData`  
`HTTP METHOD | ROUTE | {optional section} Class:methodName`  

With named parameters 
`POST|/fetch/private/data/for/:user|Class:fetchPrivateData` 

Config example  
```php
'ZXC' => [
    'Router' => [
        'methods' => ['GET' => true, 'POST' => true, 'OPTIONS' => true],
        'preflight' => 'DomainRequest:cors',
        'middleware' => [
            'auth' => 'Application\Authentication:check',
            'authAdmin' => 'Application\Authentication:checkAdmin',
        ],
        'routes' => [
            [
                'before' => ['cors'],
                'route' => 'POST|/fetch/all/products|Application\App:fetchProducts'
            ]
        ]
    ],
    'Modules' => [],
    'Autoload' => [
        '../../../server/' => true
    ]
],
```

 

## Structure
## Callbacks
## Middleware
## Allowed HTTP methods