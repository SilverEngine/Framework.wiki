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

>This command will prepare for you new migraion file in Database\Migrations\NewsMigrations.php. Please copy this and replace the default layout of the migration file.

 ```php 
       Query::create(static::$table, function($q) {
            $q->integer('id')->primary()->autoincrement();

            $q->varchar("title", 255);
            $q->varchar("seo-title", 255);
            $q->text("short_description")->nullable();
            $q->text("description")->nullable();
            $q->integer('active')->default(0);

            $q->datetime("create_at", 255)->default(new Raw('CURRENT_TIMESTAMP'));
            $q->datetime("update_at", 255)->nullable();
            $q->datetime("delete_at", 255)->nullable();
        })->execute();
```

### 2.4 Seed (bug to fix - please make manualy)
> For create new seed use command:

 ```php 
php silver g seed news
```

>This command will prepare for you new seed file in Database\Seed\NewsSeed.php. Please copy this and replace the default layout of the seed file.

 ```php 
        Seed::insert(static::$table, [
            'title'             => 'My first blog post',
            'seo_title'         => 'my-first-blog-post',
            'short_description' => 'it works!',
            'description'       => 'My first post works!',
            'active'            => 1,
        ])->execute();
```

### 2.5 Run migration and seed (bug to fix - please make manualy)

 ```php 
php silver migrate -seed
```

