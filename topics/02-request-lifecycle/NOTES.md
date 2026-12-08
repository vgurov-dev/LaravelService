# 02. Жизненный цикл запроса в Laravel

> Вскрытие №2 исследовательского проекта. Предыстория: скоуп PHP (nginx → php-fpm, цикл worker, RSHUTDOWN) — в PhpTraining, тема 06. Здесь — что происходит **внутри** `public/index.php`. Проверено по исходникам Laravel 13.45.

## От `public/index.php` до HTTP Kernel

### Что это

**Front controller** Laravel — файл `public/index.php`. Он создаёт приложение `$app` и передаёт ему запрос:

```php
// public/index.php (Laravel 13)
require __DIR__.'/../vendor/autoload.php';          // Composer autoload

$app = require_once __DIR__.'/../bootstrap/app.php'; // контейнер $app

$app->handleRequest(Request::capture());             // $_GET/$_POST/... → объект Request
```

### Как устроено внутри

`handleRequest` достаёт из контейнера **HTTP Kernel** и прогоняет запрос через него:

```php
// Illuminate\Foundation\Application::handleRequest()
$kernel = $this->make(HttpKernelContract::class);

$response = $kernel->handle($request)->send();   // обработать и отправить ответ

$kernel->terminate($request, $response);          // работа «после ответа»
```

Сам `Kernel::handle` делает три вещи: **bootstrap** → **Pipeline** с глобальным middleware → **Router**:

```php
// Illuminate\Foundation\Http\Kernel::sendRequestThroughRouter() — упрощённо
$this->bootstrap();                      // .env, config, providers...

return (new Pipeline($this->app))
    ->send($request)
    ->through($this->middleware)         // глобальный middleware
    ->then($this->dispatchToRouter());   // в конце — Router
```

Порядок bootstrap-шагов в Kernel:

```php
protected $bootstrappers = [
    LoadEnvironmentVariables::class,  // .env (если config не закэширован)
    LoadConfiguration::class,         // config/*.php или bootstrap/cache/config.php
    HandleExceptions::class,
    RegisterFacades::class,
    RegisterProviders::class,         // register() у service providers
    BootProviders::class,             // boot() у service providers
];
```

### Пример

Минимальный запрос `GET /up` (health-check из коробки) проходит так:

```text
nginx → php-fpm worker → public/index.php → $app->handleRequest()
      → Kernel::handle() → bootstrap → middleware → Router → HealthCheck
      ← Response 200 ← send()
```

### Типичные ошибки

1. **Править `public/index.php` под свою логику.** Это общая входная точка, её трогать почти никогда не нужно: маршруты — в `routes/`, middleware — в `bootstrap/app.php`.
2. **Направить nginx не на `public/`.** Тогда снаружи могут стать доступны `.env` и `vendor/`.

## Middleware как луковица

### Что это

**Middleware** — слой, через который проходит запрос по дороге к контроллеру и ответ по дороге обратно. Слои вложены друг в друга, как **луковица**: запрос идёт снаружи внутрь, ответ — изнутри наружу.

```text
запрос ─► [ A до ] ─► [ B до ] ─► [ controller ]
                                      │
ответ  ◄─ [ A после ] ◄─ [ B после ] ◄┘
```

### Как устроено внутри

Каждый middleware получает `$request` и `$next` — «следующий слой». Код **до** `$next($request)` работает на входе, код **после** — на выходе:

```php
class LogTime {
    public function handle($request, $next) {
        $start = microtime(true);
        $response = $next($request);              // идём глубже, в следующий слой
        $response['ms'] = round((microtime(true) - $start) * 1000, 2);
        return $response;
    }
}
```

Если middleware **не вызывает** `$next`, запрос дальше не идёт — это **short-circuit**:

```php
class CheckApiKey {
    public function handle($request, $next) {
        if (($request['key'] ?? null) !== 'secret') {
            return ['status' => 401];             // $next не вызван
        }
        return $next($request);
    }
}
```

**Мини-Pipeline своими руками** на `array_reduce` + `array_reverse`:

```php
$pipeline = array_reduce(
    array_reverse($pipes),
    fn ($stack, $pipe) => fn ($passable) => $pipe->handle($passable, $stack),
    $controller                                   // сердцевина луковицы
);
$response = $pipeline($request);
```

Настоящий Laravel делает то же самое:

```php
// Illuminate\Pipeline\Pipeline::then() — упрощённо
$pipeline = array_reduce(
    array_reverse($this->pipes()), $this->carry(), $this->prepareDestination($destination)
);
return $pipeline($this->passable);
```

```php
// Illuminate\Pipeline\Pipeline::carry() — упрощённо
return function ($stack, $pipe) {
    return function ($passable) use ($stack, $pipe) {
        // достаёт middleware из контейнера и вызывает $pipe->handle($passable, $stack)
    };
};
```

`$stack` здесь — это `$next`, «остаток луковицы».

### Пример

```php
$controller = fn ($r) => ['status' => 200, 'body' => 'ok'];
run([new LogTime(), new CheckApiKey()], ['key' => 'bad'], $controller);
// ['status' => 401, 'ms' => 0.0]  — CheckApiKey не пустил дальше, но LogTime снаружи замерил время
```

### Типичные ошибки

1. **Забыть `return $next($request)`.** Middleware выполнился, но ответ потерялся: вернётся `null`.
2. **Проверять доступ после `$next`.** Код после `$next` выполняется, когда контроллер уже отработал. Проверку вроде `X-Api-Key` нужно делать **до** `$next`.
3. **Забыть `array_reverse` в своём Pipeline.** Слои обернутся в обратном порядке (см. практику).

## Router, controller и обратный путь

### Что это

После глобального middleware запрос попадает в **Router**. Он находит маршрут, прогоняет запрос через **route middleware** этого маршрута и вызывает **controller**, который создаётся через **container**.

```php
// Illuminate\Routing\Router::runRouteWithinStack() — упрощённо
return (new Pipeline($this->container))
    ->send($request)
    ->through($middleware)                 // middleware маршрута: auth, throttle...
    ->then(fn ($request) => $this->prepareResponse(
        $request, $route->run()            // controller
    ));
```

```php
// Illuminate\Routing\Route::getController()
$this->controller = $this->container->make(ltrim($class, '\\'));
```

### Как устроено внутри

Весь путь туда и обратно:

```text
public/index.php
  └─ $app->handleRequest()
       └─ Kernel::handle()
            ├─ bootstrap (env, config, providers)
            └─ Pipeline: глобальный middleware
                 └─ Router::dispatch() → нашёл Route
                      └─ Pipeline: route middleware
                           └─ Controller (из container)
                      ◄─ Response
                 ◄─ middleware «после»
       ◄─ Response
  ├─ $response->send()        → клиент получил ответ
  └─ Kernel::terminate()      → terminable middleware, terminating callbacks
```

`send()` под php-fpm вызывает `fastcgi_finish_request()`: ответ уходит клиенту, а PHP продолжает работать. Поэтому `terminate()` — удобное место для работы, которую клиент ждать не должен (логи, метрики).

**Terminable middleware** — middleware с методом `terminate($request, $response)`. Kernel после отправки ответа проходит по middleware и вызывает его у тех, у кого он есть:

```php
// Illuminate\Foundation\Http\Kernel::terminateMiddleware() — упрощённо
foreach ($middlewares as $middleware) {
    $instance = $this->app->make($name);
    if (method_exists($instance, 'terminate')) {
        $instance->terminate($request, $response);
    }
}
```

### Пример

```php
// routes/web.php
Route::get('/orders/{id}', [OrderController::class, 'show'])
    ->middleware('auth');
```

```text
глобальный middleware → Router нашёл /orders/{id}
   → route middleware 'auth' → $container->make(OrderController::class)
   → show($id) → Response → назад через middleware
```

### Типичные ошибки

1. **Путать глобальный middleware и route middleware.** Глобальный срабатывает для всех запросов ещё до роутера, route middleware — только для маршрутов, где он указан, и уже после того, как маршрут найден.
2. **Думать, что `terminate()` выполнится до ответа клиенту.** Под php-fpm `send()` может закрыть соединение с клиентом через `fastcgi_finish_request()`, и только потом идёт `terminate()`.

## Kernel на каждый запрос: скоуп PHP и скоуп Laravel

### Что это

Под php-fpm **HTTP Kernel создаётся заново на каждый запрос**, вместе с контейнером `$app`, service providers и роутером. Главное правило: **PHP ничего не знает о Laravel**. Для движка Laravel — просто скрипт `index.php` и куча `require`.

```mermaid
flowchart TB
    U["Браузер"] --> N

    subgraph INFRA["Инфраструктура"]
        N["nginx: статика или try_files → index.php"]
    end

    N -- "FastCGI :9000" --> M

    subgraph PHP["Скоуп PHP: php-fpm + Zend Engine"]
        M["php-fpm master: держит pool"] --> W["worker: свободный процесс"]
        W --> R1["RINIT: $_GET, $_POST, $_SERVER"]
        R1 --> Z["Zend: файл → opcodes, или готовые из OPcache"]
        Z --> VM["Zend VM исполняет public/index.php"]
        VM --> R2["RSHUTDOWN: вся память запроса — в мусор"]
        OC[("OPcache в shared memory")] -.-> Z
    end

    VM --> L1

    subgraph LAR["Скоуп Laravel: обычный PHP-код внутри index.php"]
        L1["vendor/autoload.php"] --> L2["bootstrap/app.php: контейнер $app"]
        L2 --> L3["Kernel::bootstrap: config, providers"]
        L3 --> L4["глобальный middleware: луковица"]
        L4 --> L5["Router::dispatch → route middleware"]
        L5 --> L6["Controller из container"]
        L6 --> L7["Response ← middleware «после»"]
        L7 --> L8["send() → terminate()"]
        FC[("bootstrap/cache: config, routes, events")] -.-> L3
        FC -.-> L5
    end

    L8 --> R2
```

| | Скоуп PHP | Скоуп Laravel |
|---|---|---|
| Что это | рантайм: php-fpm и Zend Engine | библиотека PHP-кода в `vendor/` |
| Живёт | процесс worker — долго, память запроса — до `RSHUTDOWN` | только внутри запроса (в php-fpm) |
| Входная точка | цикл worker: `fcgi_accept_request()` | `public/index.php` |
| Что кэширует | **OPcache**: скомпилированный байткод | `config:cache`, `route:cache`, `event:cache`, Blade views |
| Где кэш | shared memory процессов php-fpm | файлы в `bootstrap/cache`, `storage/framework` |
| Как сбросить | `systemctl reload php-fpm` или `opcache_reset()` в веб-запросе | `php artisan optimize:clear` |
| Настройки | `php.ini`, `www.conf` (`pm.*`, `opcache.*`) | `.env`, `config/*.php` |

### Как устроено внутри

Почему пересборка на каждый запрос не так медленна: пересобираются **объекты**, а **код** и тяжёлые данные кэшируются уровнем ниже.
- **OPcache** хранит байткод классов в shared memory — файлы фреймворка не парсятся заново.
- `config:cache`, `route:cache`, `event:cache` собирают конфиги, маршруты и события в готовые PHP-файлы.
- `opcache.preload` заранее загружает классы при старте php-fpm.

Аналогия с C#: классы в php-fpm — как загруженная **сборка**, а экземпляры (`$app`, Kernel) — как объекты, которые создаются на каждый запрос и выбрасываются.

```php
// ── скоуп PHP: движок заполнил суперглобалы и запустил файл ──
// public/index.php
require __DIR__.'/../vendor/autoload.php';        // ── дальше скоуп Laravel ──
$app = require_once __DIR__.'/../bootstrap/app.php';
$app->handleRequest(Request::capture());
// конец файла → снова скоуп PHP: RSHUTDOWN, $app исчезает
```

### Пример

```text
php-fpm:  запрос 1: новый $app + Kernel → ответ → RSHUTDOWN
          запрос 2: новый $app + Kernel → ответ → RSHUTDOWN

Octane:   старт worker: $app + bootstrap один раз
          запрос 1: clone $app → ответ
          запрос 2: clone $app → ответ
```

### Типичные ошибки

1. **Думать, что «Laravel медленно стартует» из-за самого PHP.** Чаще всего время уходит на чтение сотен файлов без OPcache или на сборку конфигов и маршрутов без кэшей Laravel. Это разные слои и разные лекарства.
2. **Считать, что под php-fpm singleton в контейнере живёт между запросами.** Нет: весь контейнер исчезает в `RSHUTDOWN`. Между запросами singleton живёт только в долгоживущих workers (Octane, очереди).

## Три разных кэша

### Что это

| Кэш | Что хранит | Где | Как сбросить |
|---|---|---|---|
| **Файловые кэши Laravel** | config, routes, events, скомпилированные Blade | `bootstrap/cache`, `storage/framework/views` | `php artisan optimize:clear` |
| **Кэш данных приложения** | твои данные: результаты запросов, счётчики | Redis, file-store и т. п. | `php artisan cache:clear` |
| **OPcache** | opcodes (скомпилированные классы) | shared memory php-fpm | `reload` php-fpm или `opcache_reset()` в веб-запросе |

```bash
php artisan optimize        # собрать: config, events, routes, views
#  → bootstrap/cache/config.php, events.php, routes-v7.php
#  → storage/framework/views/*.php

php artisan optimize:clear  # удалить всё это
```

Проверено в Laravel 13: `optimize` запускает `config:cache`, `event:cache`, `route:cache`, `view:cache`. А `optimize:clear` дополнительно запускает `cache:clear` (кэш **данных**) и `clear-compiled`. Так что `optimize:clear` заодно чистит и кэш данных приложения — имей в виду.

`php artisan` — отдельный CLI-процесс со своим OPcache (обычно выключенным), поэтому до OPcache php-fpm он **не достаёт**.

### Как устроено внутри

**Как пишутся кэши Laravel.** `config:cache` загружает все конфиги и записывает результат в файл **как PHP-код** через `var_export`:

```php
// Illuminate\Foundation\Console\ConfigCacheCommand::handle() — упрощённо
$this->callSilent('config:clear');
$config = $this->getFreshConfiguration();          // прочитали .env и config/*.php

$this->files->replace(
    $this->laravel->getCachedConfigPath(),         // bootstrap/cache/config.php
    '<?php return '.var_export($config, true).';'.PHP_EOL
);
```

На каждом запросе, на шаге bootstrap, Laravel проверяет, есть ли этот файл:

```php
// Illuminate\Foundation\Bootstrap\LoadConfiguration::bootstrap() — упрощённо
if (file_exists($cached = $app->getCachedConfigPath())) {
    $items = require $cached;               // один require — и весь конфиг готов
} else {
    $this->loadConfigurationFiles($app, $config);   // .env + config/*.php
}
```

А шаг перед ним, `LoadEnvironmentVariables`, при наличии кэша конфига **вообще не читает `.env`**:

```php
if ($app->configurationIsCached()) {
    return;
}
```

**`route:cache`** пишет файл по шаблону (stub). Это не `return [...]`, а вызов, который кладёт скомпилированные маршруты в роутер:

```php
// bootstrap/cache/routes-v7.php (Laravel 13)
<?php

app('router')->setCompiledRoutes(
    array ( /* скомпилированные маршруты */ )
);
```

**Blade** ленивый, как OPcache: при первом рендере шаблон `.blade.php` компилируется в обычный PHP в `storage/framework/views/<хэш>.php`. Если исходник новее, файл пересобирается. `view:cache` компилирует все шаблоны заранее.

**Как они сцепляются.** Кэш Laravel — это **PHP-файл**. Значит, `require bootstrap/cache/config.php` подхватывает OPcache, и массив конфига ложится в shared memory:

```text
artisan config:cache → bootstrap/cache/config.php → (require) → OPcache → shared memory
     скоуп Laravel            файл на диске              скоуп PHP
```

### Пример: типичный деплой

```bash
git pull
composer install --no-dev --optimize-autoloader   # classmap для autoload
php artisan optimize:clear
php artisan optimize                               # свежие config/routes/events/views
php artisan migrate --force
sudo systemctl reload php8.4-fpm                   # сбросить OPcache со старыми классами
```

### Типичные ошибки

1. **Вызывать `env()` вне `config/*.php` после `config:cache`.** `.env` не загружается, и `env()` вернёт `null`. Проверено: с кэшем `env('APP_NAME')` → `NULL`, а `config('app.name')` → значение из файла. Правило: `env()` только в `config/*.php`, в коде — `config('app.name')`.
2. **Поменял `.env` и сделал `reload php-fpm`.** Не поможет: в `bootstrap/cache/config.php` вшит снимок на момент `config:cache`. Нужно снова `php artisan config:cache`, потом reload.
3. **Думать, что `cache:clear` чистит классы или конфиг.** Он чистит кэш **данных** приложения.

## Практика

1. Зачем в `Pipeline::then` нужен `array_reverse`? Что изменится в порядке слоёв луковицы, если его убрать? Подсказка: `array_reduce` идёт по массиву слева направо и каждый раз оборачивает уже собранное.
2. Напиши middleware, который проверяет заголовок `X-Api-Key` и отдаёт 401, если ключа нет или он неверный. Где будет проверка — до или после `$next($request)` — и почему?
3. К какому слою (PHP или Laravel) и к какому кэшу относится каждая проблема, и что ты будешь делать?
   - сайт отвечает `502 Bad Gateway` под нагрузкой;
   - новый маршрут из `routes/web.php` отдаёт 404 на проде;
   - после деплоя исправленный метод контроллера ведёт себя по-старому.
4. Почему `route:cache` ускоряет запрос? Что именно Laravel не делает на каждом запросе, если файл `bootstrap/cache/routes-v7.php` есть?
