# Welcome to the Framework wiki!
## CLI commands

### Create
> Controller
```php
  php silver g controller {name}
```

> Model
```php
  php silver g model {name}
```

> View
```php
  php silver g view {name}
```

> Helpers
```php
  php silver g helper {name}
```

> Facade
```php
  php silver g facade{name}
```

## Routes

> ```phpRoute legend:  Route :: [methode] ('[url]','[controller @ method]', '[RouteName]'. '[middlewares]');```

### GET
```php
  Route::get('/', 'Welcome@get', 'home');
```

### POST
```php
  Route::post('/', 'Welcome@post', 'home');
```

### PUT
```php
  Route::put('/', 'Welcome@post', 'home');
```

### DELETE
```php
  Route::delete('/', 'Welcome@post', 'home');
```

### ANY
```php
  Route::any('/', 'Welcome@post', 'home');
```

### RESOURCE
```php
  Route::resource('/', 'Welcome@post', 'home');
```

### Group & Prefix
```php
Route::group(['prefix' => 'admin'], function(){
  Route::resource('/', 'ControllerName@Method', 'route_name');
});
```
