# Ghost Template engine 
```php
```
## Functions

### Helpers
> Route
```php 
<a href="{{ route('home') }}"></a>
```
> url
```php 
<a href="{{ url('/home') }}"></a>
```
> lang
```php 
{{ lang('master.title') }}
```

> or
```php 
{{ $data->title ?: 'empty' }}
```

### Debug
> dump and die
```php 
{{ dd($test) }}
```

> not dump and die
```php 
{{ ndd($test) }}
```

### Statments
> if
> if else
> else


> example
```php 
#if(true)
<p>is true</p>
#else
<p>is not true</p>
#endif
```

## Loops
```php 
#foreach($item as $row) 
  {{ $row->id }}
#endforeach 
```

```php 
#for($i=0; $i <= 10; $i++)  
 ... your code here ...
#endfor 
```

## Caller files

> App\Views\welcome.ghost.php

```html
{{ extends('layouts.master') }}

#set(content)

   {{ include('includes.navbar') }}
   Welcome to SilverEngine
   <!-- {{ component('comments') }} -->
#end
```


## Extend layouts

> App\Views\extends\master.ghost.tpl

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <title>Bootstrap Example</title>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="stylesheet" href="styles.css">
</head>
<body>
   #block(content)
</body>
</html>
```

## Includes

> App\Views\...\sidebar.ghost.tpl

```html
<div class="sidebar">
   <ul>
      <li><a href="#">Home</a></li>
   </ul>
</div>
```

## Components

Components provide direct access to the model on dynamical way  in controller use 
```php 
View::make('...')->withComponent('name');
```

> App\Views\components\comments.ghost.tpl

```html
<div class="comments">
   <ul>
      #foreach($example as $data) 
        <li>{{ $data->title }}</li>
      #endforeach
   </ul>
</div>
```
