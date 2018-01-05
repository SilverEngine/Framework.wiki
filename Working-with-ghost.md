# Ghost Template engine 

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

