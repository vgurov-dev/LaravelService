# 01. Octane и жизненный цикл

> Отправная точка для будущего обсуждения. Предыстория: в PhpTraining, тема 04, мы разобрали статические свойства и **shared-nothing** под php-fpm.

## Что это

**Laravel Octane** — пакет Laravel, который держит приложение загруженным в **долгоживущих воркерах** (серверы приложений **Swoole**, **RoadRunner**, **FrankenPHP**). Вместо классической модели php-fpm, где приложение поднимается заново на каждый запрос (**boot-per-request**), воркер Octane загружает Laravel один раз и обслуживает много запросов подряд.

Метафора: php-fpm — это повар, который на каждый заказ заново достаёт кастрюли и потом всё убирает. Octane — повар, который один раз разложил всё на столе и готовит заказ за заказом. Быстрее, но если на столе остались крошки от прошлого блюда, они попадут в следующее.

## Как устроено внутри

- **php-fpm:** запрос → загрузить `vendor/autoload.php` → создать приложение → зарегистрировать и загрузить **service providers** (`register` / `boot`) → обработать запрос → всё уничтожить. Статика, **singletons** и глобальное состояние умирают вместе с запросом.
- **Octane:** воркер стартует → приложение и **container** загружаются один раз → дальше цикл «запрос → обработка → сброс части состояния». Методы `register` и `boot` у providers выполняются **один раз**, при старте воркера.

Отсюда выигрыш в скорости и главная цена: всё, что живёт дольше одного запроса (статические свойства, singletons, глобальные переменные), переживает запрос и может достаться следующему пользователю. Octane сам сбрасывает состояние ядра фреймворка (auth, сессии, cookies), но про состояние *твоего* кода он не знает.

## Пример: статический кэш, который утекает между пользователями

```php
class CurrentUserProfile
{
    private static ?array $cache = null;

    public static function get(int $userId): array
    {
        if (self::$cache === null) {
            self::$cache = loadProfileFromDb($userId);
        }
        return self::$cache;
    }
}
```

Под php-fpm всё безопасно: после ответа кэш исчезает. В Octane:

1. Запрос Алисы → `self::$cache` заполняется профилем Алисы.
2. Запрос Боба → `self::$cache !== null`, поэтому Боб получает **профиль Алисы**.

Тот же эффект дают singleton, который хранит текущего пользователя, или сервис, получивший `Request` в конструкторе при старте воркера: на следующих запросах там будет старый `Request`.

## Как с этим живут (коротко, без кода)

- **Scoped bindings:** `$this->app->scoped(...)` вместо `singleton()` для сервисов с данными запроса. Octane забывает такие экземпляры в конце операции (listener `FlushTemporaryContainerInstances`).
- **Сброс состояния:** свой listener на событие завершения запроса (`RequestTerminated`) или список сервисов в `flush` в `config/octane.php`.
- **`max_requests`:** воркер перезапускается после N запросов (по умолчанию 500). Это страховка от утечек памяти, но не защита от утечки данных: между перезапусками запросы всё равно делят состояние.

## Вопросы для обсуждения

1. Почему статический кэш из примера под php-fpm безопасен, а в Octane опасен? Что именно меняется в жизненном цикле процесса?
2. Чем **singleton** в container отличается от **static property** с точки зрения времени жизни? А чем от них отличается **scoped**?
3. Если сервис получил `Request` или `config` в конструкторе при старте воркера, что он увидит на десятом запросе? Как этого избежать?
4. Защищает ли `max_requests` от утечки данных между пользователями или только от роста памяти? Почему?
5. Сервис хранит текущего покупателя в `$this->buyer` и зарегистрирован через `singleton`. Приложение переводят на Octane. Что увидит второй покупатель и как это исправить?

## Песочница на каждый запрос: `clone $app`

### Что это

В Octane приложение и **container** собираются один раз при старте worker, а на каждый запрос Octane делает **копию** эталонного `$app` — **sandbox** (песочницу). Запрос работает в песочнице, после ответа песочница выбрасывается.

```php
// упрощённо, по мотивам Laravel\Octane\Worker (Octane 2.26)
$app = require 'bootstrap/app.php';          // один раз при старте worker
$app->bootstrapWith($bootstrappers);         // providers загружены один раз

while ($request = $worker->nextRequest()) {
    $sandbox = clone $app;                   // песочница на один запрос
    $response = $sandbox->make(Kernel::class)->handle($request);
    $worker->respond($response);
    $sandbox->make(Kernel::class)->terminate($request, $response);
    unset($sandbox);                         // песочницу выбрасываем, $app живёт дальше
}
```

Комментарий в самом `Worker::handle`:

```php
// We will clone the application instance so that we have a clean copy to switch
// back to once the request has been handled. This allows us to easily delete
// certain instances that got resolved / mutated during a previous request.
CurrentApplication::set($sandbox = clone $this->app);
```

То есть `clone` нужен, чтобы **защитить эталонный `$app`**: всё, что запрос поменяет в контейнере (текущий `request`, привязки через `instance()`), останется в песочнице.

### Как устроено внутри

Подвох: `clone` в PHP **поверхностный** (**shallow copy**). Сам объект контейнера копируется, а объекты внутри него — нет: копируются только ссылки на них.

```php
class Cart { public array $items = []; }

$app = new stdClass();
$app->cart = new Cart();

$sandbox = clone $app;
$sandbox->cart->items[] = 'чужой товар';

var_dump($app->cart->items);   // ['чужой товар'] — эталон тоже «испачкан»
```

Проверено на PHP 8.4. Поэтому **singleton**, созданный ещё при bootstrap, общий для всех песочниц. Если он запомнит пользователя, тот «протечёт» в следующий запрос. Именно поэтому утечки в Octane всё равно случаются.

Глубокую копию можно сделать через `__clone()`, но Laravel не делает глубокую копию всех сервисов: это было бы слишком дорого.

### Пример

```php
class BuyerContext { public ?string $buyer = null; }
class Container { public array $instances = []; }   // упрощённая модель контейнера

$app = new Container();
// singleton создан при старте worker и лежит в эталонном $app
$app->instances[BuyerContext::class] = new BuyerContext();

$sandbox1 = clone $app;
$sandbox1->instances[BuyerContext::class]->buyer = 'Алиса';

$sandbox2 = clone $app;   // новый запрос, новый покупатель
echo $sandbox2->instances[BuyerContext::class]->buyer;   // Алиса!
```

### Типичные ошибки

1. **Думать, что `clone $app` полностью изолирует запросы.** Изолируется только сам контейнер, а не объекты-singletons внутри него.
2. **Хранить данные пользователя в singleton, созданном при старте worker.** Для таких сервисов есть `scoped` (см. «Термины»).

## Термины

### Singleton

**Singleton** (паттерн **GoF**) — класс, у которого может быть только один экземпляр. Классика: приватный конструктор и статический метод, который создаёт объект один раз:

```php
class Config
{
    private static ?Config $instance = null;
    private function __construct() {}          // снаружи new Config() нельзя

    public static function get(): Config
    {
        return self::$instance ??= new Config();   // создаём только при первом вызове
    }
}
var_dump(Config::get() === Config::get());   // bool(true)
```

В **Laravel container** слово «singleton» означает другое: не запрет на `new`, а **правило контейнера**, сколько экземпляров он хранит.

| Регистрация | Что отдаёт контейнер | Время жизни в Octane | Аналог в ASP.NET Core |
|---|---|---|---|
| `$app->bind(X::class)` | новый объект при каждом `make()` | новый при каждом `make()` | `AddTransient` |
| `$app->singleton(X::class)` | один и тот же объект | живёт между запросами | `AddSingleton` |
| `$app->scoped(X::class)` | один объект внутри «области» | сбрасывается после запроса | `AddScoped` |

```php
$c = new Illuminate\Container\Container();
class Svc {}

$c->bind(Svc::class);
$c->singleton('single', Svc::class);
$c->scoped('scoped', Svc::class);

var_dump($c->make(Svc::class) === $c->make(Svc::class));    // false — каждый раз новый
var_dump($c->make('single') === $c->make('single'));       // true
$a = $c->make('scoped');
$c->forgetScopedInstances();                                // граница запроса
var_dump($a === $c->make('scoped'));                        // false — создан заново
```

Проверено на контейнере Laravel 13. Под php-fpm разница почти не важна: процесс всё равно умирает после запроса, и singleton там живёт один запрос. В Octane разница критична.

```csharp
services.AddSingleton<Cart>();   // один на всё приложение, общий для всех запросов
services.AddScoped<Cart>();      // новый на каждый запрос
```

### `clone $app` как «создание scope»

`clone $app` в Octane похож на создание **scope** в ASP.NET Core: для запроса создаётся своя область. Но scoped-сервисы свежие только если их сбросил Octane (`forgetScopedInstances`), а singletons общие, потому что клон поверхностный.

```text
php-fpm:  запрос → новый $app с нуля → умер вместе с запросом
          клонировать нечего, общего ничего нет

Octane:   процесс живёт долго, $app собран один раз (как static в C#)
          на запрос: $sandbox = clone $app   ← попытка изолировать
          но clone поверхностный: singleton-объекты внутри общие
```

Положил в singleton покупателя `$this->buyer` — следующий запрос его увидит, как `static`-поле, которое делят все потоки ThreadPool в C#.

## Singleton: лазейки и починка

### Что это

У классического **singleton** (паттерн **GoF**) одна точка входа — `Config::get()`. Чтобы никто не сделал второй объект в обход неё, конструктор делают `private`:

```php
$a = Config::get();
$b = new Config();   // Error: Call to private Config::__construct() from global scope
```

Но есть лазейка: **`clone`**. При клонировании конструктор **не вызывается**, поэтому `private __construct` не мешает:

```php
class Config
{
    private static ?Config $instance = null;
    private function __construct() {}

    public static function get(): Config
    {
        return self::$instance ??= new Config();
    }
}

$a = Config::get();
$b = clone $a;        // конструктор не вызывается → private не спасает
var_dump($a === $b);  // bool(false) — уже два объекта!
```

Проверено на PHP 8.4.

### Как устроено внутри

За клонирование отвечает магический метод **`__clone()`**: PHP вызывает его на новом объекте сразу после копирования.

Мелочь про названия: в PHP **нет** класса `NotImplementedException` (он есть в C#). Для «так делать нельзя» в PHP есть `LogicException`.

### Практика

1. Что дописать в класс `Config` одной строкой, чтобы `clone $a` падал с ошибкой, как `new Config()`? Какой магический метод и какая видимость?

## Оператор `??=`: null coalescing assignment

### Что это

**`??=`** (**null coalescing assignment**, PHP 7.4) — это `??` вместе с присваиванием: «если слева `null`, положи значение справа, иначе не трогай».

```php
$this->buyer ??= auth()->user();

// то же самое длинно:
if ($this->buyer === null) {
    $this->buyer = auth()->user();
}
```

Такой же оператор есть в JS (ES2021), см. JsTraining, тема 01.

### Как устроено внутри

В Octane singleton-объект живёт между запросами (см. раздел про `clone $app`). Поэтому:

```php
class PriceService {
    private ?Buyer $buyer = null;

    public function buyer(): Buyer {
        return $this->buyer ??= auth()->user();   // ← присвоится только ОДИН раз за жизнь worker
    }
}

// запрос 1 (Иванов): $this->buyer = Иванов
// запрос 2 (Петров) попал в тот же worker: ??= видит, что не null → вернёт Иванова
```

Петров может увидеть цены, скидки, а может и корзину Иванова. И это случится не всегда, а только если запрос попал в тот же worker. Такие баги самые противные: «у меня не воспроизводится».

### Типичные ошибки

1. **Считать `??=` «ленивым кэшем» без оглядки на время жизни объекта.** В php-fpm объект умирает после запроса, в Octane — нет.
2. **Путать `??=` и обычное `=`.** `=` перезапишет всегда, `??=` — только если слева `null`.

## PriceService: путь А vs путь Б

### Что это

Проблема: singleton + состояние пользователя в свойстве.

```php
// ПРОБЛЕМА: singleton + состояние в свойстве
$this->app->singleton(PriceService::class);

class PriceService {
    private ?Buyer $buyer = null;

    public function price(Product $p): float {
        $this->buyer ??= auth()->user();          // запомнили Иванова навсегда
        return $p->price * $this->buyer->discount;
    }
}
```

Два пути починки:

```php
// ПУТЬ А: меняем регистрацию, класс не трогаем
$this->app->scoped(PriceService::class);   // на каждый запрос свежий объект
```

```php
// ПУТЬ Б: класс ничего не запоминает, покупателя передают снаружи
class PriceService {
    public function price(Product $p, Buyer $buyer): float {
        return $p->price * $buyer->discount;   // свойств нет — утекать нечему
    }
}

// в контроллере:
$service->price($product, $request->user());
```

### Вопрос (обсудили)

Через полгода новый разработчик видит `scoped`, думает «а зачем, пусть будет `singleton`, так быстрее» и меняет строку. Что случится в варианте А, а что в варианте Б? Какой из двух ты бы принял на code review в Riv?

### Вывод

Влад выбрал **путь Б**, и на code review в Riv это тоже правильный выбор.

```php
// А: безопасность держится на одной строчке в провайдере
$this->app->scoped(PriceService::class);    // поменяли на singleton → баг вернулся

// Б: безопасность встроена в сам класс
public function price(Product $p, Buyer $buyer): float  // свойств нет — утекать нечему
// singleton, scoped, bind — без разницы, работает одинаково
```

- **Б** безопасен при любом **lifetime** (`singleton`, `scoped` или `bind`), потому что в его свойствах нет данных запроса.
- **А** зависит от одной строки в провайдере: кто-то поменяет её обратно на `singleton` — и баг вернётся.

Правило: **сервис без состояния (stateless) безопасен при любом lifetime**. Данные запроса (пользователь, корзина, язык) передавай аргументами, а не храни в свойствах.

Путь А годится как быстрая заплатка, если класс большой и переписать его сразу нельзя.

### Вопрос (ответили, разбор ниже)

Какие сервисы спокойно можно оставить `singleton` даже в Octane? Подумай о том, что не меняется от запроса к запросу.

## Какие сервисы можно `singleton`: сортировка

### Что это

Пять сервисов, у каждого написано, что лежит в его свойствах. Задача — разложить их на две кучки: «можно `singleton` в Octane» и «нельзя».

```php
class TaxCalculator   { private float $vatRate = 0.20; }        // ставка НДС из конфига
class CurrentCart     { private array $items = []; }             // товары в корзине
class HttpClient      { private string $baseUrl; }               // адрес внешнего API
class LocaleService   { private string $lang; }                  // язык, взят из заголовка запроса
class SlugGenerator   { /* свойств нет, только метод make() */ }
```

Проверочный вопрос к каждому: **«у двух разных покупателей это значение будет одинаковым или разным?»**

### Как устроено внутри

| Сервис | Что в свойствах | Ответ Влада сначала | Итог |
|---|---|---|---|
| `TaxCalculator` | ставка НДС из конфига | можно | ✅ можно |
| `HttpClient` | адрес внешнего API | можно | ✅ можно |
| `SlugGenerator` | свойств нет | можно | ✅ можно |
| `LocaleService` | язык из заголовка запроса | можно ❌ | ❌ нельзя |
| `CurrentCart` | товары в корзине | нельзя | ❌ нельзя |

Влад сначала положил `LocaleService` в «можно», потом сам поправил: язык выбирает пользователь, значит это его данные. Прогон через Octane:

```php
class LocaleService { private string $lang; }   // язык, взят из заголовка запроса

// запрос 1: немец, Accept-Language: de  → $this->lang = 'de'
// запрос 2: русский, Accept-Language: ru, тот же worker → увидит 'de'
```

### Пример: ловушка с конструктором

Аргумент можно случайно спрятать в **конструктор**, и тогда он снова становится состоянием:

```php
class PriceService {
    public function __construct(private Request $request) {}   // ← внедрили Request
}
$this->app->singleton(PriceService::class);
// Octane: объект собран на ПЕРВОМ запросе → $this->request навсегда первый
```

Получается то же, что с `$this->buyer`, только глубже. Поэтому в конструктор кладут то, что живёт долго (конфиг, HTTP-клиент, репозиторий), а данные запроса передают параметром метода. Такой метод — **чистая функция** (**pure function**): результат зависит только от аргументов, его легко тестировать, и в Octane он безопасен сам собой.

### Типичные ошибки

1. **Смотреть только на имя сервиса, а не на то, что лежит в его свойствах.** `LocaleService` звучит как «настройка», но язык пришёл из запроса.
2. **Прятать данные запроса в конструктор singleton.**

## Плюсы `singleton`

### Что это

**1. Экономия на создании.** Если объект дорогой (подключение к БД, HTTP-клиент с пулом соединений, разбор большого конфига), его собирают один раз:

```php
$this->app->bind(Db::class);       // app(Db::class) дважды → два подключения к БД
$this->app->singleton(Db::class);  // app(Db::class) дважды → одно и то же подключение
```

**2. Один на всех.** Иногда важно, чтобы объект был именно один: логгер, диспетчер событий, подключение к БД. Все части приложения работают с одним и тем же экземпляром, а не каждая со своим.

### Как устроено внутри

Насколько долго живёт singleton, зависит от сервера:

```text
php-fpm:  singleton живёт ОДИН запрос → экономия только внутри запроса
Octane:   singleton живёт ВСЮ жизнь worker → экономия на каждом запросе
          (в этом и главный выигрыш Octane — и главный риск утечек)
```

### Практика

1. В Riv под php-fpm за один запрос `app(Db::class)` вызывают 10 раз. Сколько подключений создастся с `bind`, сколько с `singleton`, и сколько `singleton` сэкономит между двумя разными запросами?

## Два вида утечек в Octane

### Что это

Главный источник — данные пользователя в долгоживущем объекте. Но утечек бывает два вида, и источники у них разные.

**1. Утечка данных:** чужой язык, корзина, покупатель (см. `LocaleService` и `CurrentCart` выше).

**2. Утечка памяти:** приватных данных никто не видит, просто память копится:

```php
class ProductRepo {
    private static array $cache = [];

    public function find(int $id): Product {
        return self::$cache[$id] ??= Product::find($id);   // под fpm сбросится в конце запроса
    }                                                      // в Octane растёт, пока worker не лопнет
}
```

У Octane есть аналог `pm.max_requests` из php-fpm (проверено в Octane 2.26: по умолчанию 500):

```bash
php artisan octane:start --max-requests=500   # перезапустить worker после 500 запросов
```

### Как устроено внутри

Ещё один источник — **чужой код**. Ты спроектировал правильно, а сторонний пакет держит `static`-свойство или singleton с данными запроса, и ты об этом не знаешь, пока не поймаешь баг. Поэтому перед переездом на Octane пакеты проверяют на совместимость.

```text
                утечка данных            утечка памяти
твой код        $this->buyer             static $cache
чужой пакет     static с юзером          растущие массивы/слушатели
```
