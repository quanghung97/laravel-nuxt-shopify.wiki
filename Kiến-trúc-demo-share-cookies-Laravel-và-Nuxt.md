## Bước 1:
Cài đặt laravel và `enable port` ngoài 80
Cài đặt nuxt-client theo trang chủ nuxt.org
Theo cá nhân để thuận lợi demo, tại thư mục gốc của laravel và cài nuxt ở đó
## Bước 2:
với mode spa: tại `layouts/default.vue` sẽ là lúc có action `FetchData` đi vào hoạt động để lấy xác thực người dùng
với mode universal: tại `store/index.js` sẽ là lúc nuxtServerInit để chạy cho mọi pages đều duy trì đăng nhập (SSR)
## Bước 3:
- config port tên miền ảo cho nuxt và laravel tham khảo trên mạng
- example:
`api.laravelserver.local:8000` dành cho laravel
`client.laravelserver.local` dành cho nuxt
## Bước 4:
cài đặt `barryvdh/laravel-cors` tham khảo trên github để gọi API cùng 1 origin 
lưu ý: tại `config/cors.php` `'supportsCredentials' => true,`
tại app/Http/Kernel.php

`  'api' => [`
             `\App\Http\Middleware\EncryptCookies::class,`
             `\Illuminate\Cookie\Middleware\AddQueuedCookiesToResponse::class,`
             `\Illuminate\Session\Middleware\StartSession::class,`
             `'throttle:60,1',`
             `'bindings',`
        `],`

tại config/session.php

`'domain' => '.laravelserver.local',`

tại config/auth.php

`'api' => [
            'driver' => 'session',
            'provider' => 'users',
        ],`

ở plugin axios của nuxt có `withCredentials = true`
## Bước 5:
migrate DB mặc định
fake user
test some routes
-> enjoy