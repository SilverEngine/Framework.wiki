# Welcome to the Framework wiki!

> Webpage [silverengine.net](https://silverengine.net)

> Documentation [Documentation](https://silverengine.net/docs)

## Download and setup

> 1. Download master version 1.0.3 [Download now](https://github.com/SilverEngine/Framework/releases/tag/1.0.3)
> 2. Setup host configuration for webserver  apache2 or nginix and point to  public/ directory
> 3. Run composer update

## Tutorial how to create a blog
> We prepare simple tutorial how to work with SilverEngine  [How to create a blog](https://github.com/SilverEngine/Framework/wiki/Create-a-blog)

## Tutorial how to use ReflectORM  (SilverEngine ORM)
> We prepare simple tutorial how to work with SilverEngine  [ReflectORM](https://github.com/SilverEngine/Framework/wiki/ReflectORM)

## Tutorial how to use Ghost TE (Ghost template engine)
> Our brand new Template engine - tutorials still WIP  [How to work with Ghost template engine](https://github.com/SilverEngine/Framework/wiki/Working-with-ghost)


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
