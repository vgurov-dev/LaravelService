# LaravelService

Учебный репозиторий: разбираем **Laravel** и то, как он устроен под капотом. Опираемся на чистый PHP из [PhpTraining](https://github.com/vgurov-dev/PhpTraining) и смотрим, что фреймворк добавляет сверху: жизненный цикл, **service container**, **service providers**, очереди, долгоживущие воркеры.

## Карта курса

Статусы: ⬜ не начата · 🟨 в процессе · ✅ пройдена

| # | Тема | О чём | Статус |
|---|------|-------|--------|
| 01 | [Octane и жизненный цикл](topics/01-octane-lifecycle/) | boot-per-request против долгоживущих воркеров, `shared-nothing` ломается, утечки состояния между запросами | 🟨 |
| 02 | [Жизненный цикл запроса в Laravel](topics/02-request-lifecycle/) | `public/index.php` → HTTP Kernel → middleware-луковица → Router → controller, три разных кэша, деплой | 🟨 |
| 03 | [Кэш и инвалидация](topics/03-cache-invalidation/) | Redis вместо `static`-кэша, TTL, инвалидация при записи, ETL и события, cache stampede, CAP vs PACELC | 🟨 |
