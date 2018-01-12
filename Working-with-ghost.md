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

### Debug
> dump and die
```php 
{{ dd($test) }}
```

> not dump and die
```php 
{{ ndd($test) }}
```

### statments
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

## loops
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

   Welcome to SilverEngine

#end
```


## Extend layouts

> App\Views\extends\master.ghost.php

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

