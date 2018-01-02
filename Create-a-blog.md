# Create a blog from scratch with SE

## 1. Prepare envirement

### 1.1 local env
> Let's set up local env for our new database table. Open local.env.php and edit configuration to your needs.

 ```php
    "local"   => [
        'service'       => true,
        'driver'        => 'mysql',
        'hostname'      => 'localhost',
        'username'      => 'silver',
        'password'      => 'secret',
        'basename'      => 'youtdatabase',
        'limit_request' => 25,
     ]
```


## 2. Create resources and DB

### 2.1 Resources
> Open console window inside your project and type: 

 ```php 
php silver g controller news

```

> this command will prepare for you new App\Conrollers\NewsController.php and add new line inside App\Route.php.

### 2.2 Models
> For create new model use command:

 ```php
php silver g model news
```

>This command will prepare for you new model called App\Models\News.php

### 2.3 Migrations (bug to fix - please make manualy)
> For create new migration use command:

 ```php 
php silver g migrations news
```

>This command will prepare for you new migraion file in Database\Migrations\NewsMigrations.php

### 2.4 Seed (bug to fix - please make manualy)
> For create new seed use command:

 ```php 
php silver g seed news
```

### 2.5 Run migration and seed (bug to fix - please make manualy)

 ```php 
php silver migrate -seed
```

