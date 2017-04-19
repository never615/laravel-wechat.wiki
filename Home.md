在完成readme中的配置之后

## 安装

### 创建需要的表
 `php artisan migrate`

## 开放平台相关
### 路由中添加:
```
//开放平台回调,接收component_ticket等
Route::any('/platform/callback', '\Overtrue\LaravelWechat\Controllers\WechatOpenPlatformController@serve');
//第三方公众号请求授权
Route::get('/platform/auth', '\Overtrue\LaravelWechat\Controllers\WechatOpenPlatformController@auth');
//第三方公众号请求授权回调
Route::get('/platform/auth/callback','\Overtrue\LaravelWechat\Controllers\WechatOpenPlatformController@authCallback');
```
### 注册中间件
```
 "wechat.public_oauth" => \Overtrue\LaravelWechat\Middleware\PublicPlatformOAuthAuthenticate::class,

```
### 获取微信用户的信息例子
```
 Route::group(['middleware' => ['wechat.public_oauth']], function ($route) {
            Route::get('/user1', function () {
                $user = session('wechat.oauth_user'); // 拿到授权用户资料
                dd($user);
            });
});
```
### 配置appid
* 在header中配置:`APP-ID:xx`
* 在请求参数中拼接:`?app_id=xxx`
* url的第一段:[appid].xxx.com

