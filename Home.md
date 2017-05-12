在完成readme中的配置之后

###  安装
`php artisan wechat:install`

### 数据库,database.php中添加
```
        'wechat_public'=>[
            'driver' => 'pgsql',
            'host' => env('DB_HOST', '127.0.0.1'),
            'port' => env('DB_PORT', '5432'),
            'database' => env('WECAHT_DB_DATABASE', 'forge'),
            'username' => env('DB_USERNAME', 'forge'),
            'password' => env('DB_PASSWORD', ''),
            'charset' => 'utf8',
            'prefix' => '',
            'schema' => 'public',
            'sslmode' => 'prefer',
        ]
```


## 开放平台相关



### 配置uuid
* 在header中配置:`UUID:xx`
* 在请求参数中拼接:`?uuid=xxx`


