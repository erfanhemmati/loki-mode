# PHP and Laravel Reference Patterns

Detailed recipes that back the slimmer `skills/php.md` and `skills/laravel.md` modules. Load on demand when implementing one of the patterns below.

## Contents

1. [PHP Architecture Patterns](#php-architecture-patterns)
2. [Eloquent Recipes](#eloquent-recipes)
3. [Queue and Job Patterns](#queue-and-job-patterns)
4. [API Design (Sanctum, Resources, Versioning)](#api-design)
5. [Multi-Tenant Laravel](#multi-tenant-laravel)
6. [Filament Admin Patterns](#filament-admin-patterns)
7. [Livewire / Inertia / Blade Choice](#frontend-pairing)
8. [Package Authoring](#package-authoring)
9. [Doctrine vs Eloquent](#doctrine-vs-eloquent)
10. [Testing Recipes](#testing-recipes)
11. [Deployment Templates](#deployment-templates)
12. [Healing Legacy PHP](#healing-legacy-php)

---

## PHP Architecture Patterns

### Hexagonal / Ports and Adapters in PHP

For long-lived enterprise apps, separate the domain from framework concerns. Laravel is comfortable here if you treat `App\Domain\*` as framework-free.

```
src/
├── Domain/                  # Pure PHP. No facades, no Eloquent.
│   ├── Order/
│   │   ├── Order.php        # Aggregate root
│   │   ├── OrderId.php      # Value object
│   │   ├── OrderStatus.php  # Enum
│   │   └── OrderRepository.php  # Interface (port)
│   └── Shared/
├── Application/             # Use cases / commands
│   └── Order/PlaceOrder.php
├── Infrastructure/          # Framework-bound (adapter)
│   ├── Persistence/EloquentOrderRepository.php
│   └── Http/Controllers/
```

The domain has zero Laravel imports. Repositories are interfaces in `Domain`, implementations in `Infrastructure`. Bind in a service provider:

```php
$this->app->bind(OrderRepository::class, EloquentOrderRepository::class);
```

This pays off when:
- The codebase outlives a Laravel major version
- You unit-test domain logic without booting the framework (10x faster)
- Multiple delivery mechanisms exist (HTTP, CLI, queue worker, gRPC)

It overcomplicates < 20kLOC apps. Don't impose it on a CRUD admin tool.

### Value Objects vs Primitive Obsession

```php
final class EmailAddress
{
    public function __construct(public readonly string $value)
    {
        if (! filter_var($value, FILTER_VALIDATE_EMAIL)) {
            throw new InvalidArgumentException("Invalid email: {$value}");
        }
    }

    public function domain(): string { return substr($this->value, strpos($this->value, '@') + 1); }
    public function equals(self $other): bool { return $this->value === $other->value; }
    public function __toString(): string { return $this->value; }
}
```

Validate at construction, never store invalid state. Eloquent casts via `Castable`:

```php
// On the model
protected function casts(): array { return ['email' => EmailAddress::class]; }
```

### Result / Either Types

PHP has no native result type, but PHP 8.1 enums + sealed-style hierarchies cover most needs:

```php
abstract class Result
{
    public static function ok(mixed $value): Ok { return new Ok($value); }
    public static function err(string $error): Err { return new Err($error); }
}
final class Ok extends Result { public function __construct(public readonly mixed $value) {} }
final class Err extends Result { public function __construct(public readonly string $error) {} }
```

Worth it when exceptions would be control flow ("user not found" is not exceptional). Otherwise stick with typed exceptions.

---

## Eloquent Recipes

### Single Table Inheritance

```php
abstract class Vehicle extends Model
{
    protected $table = 'vehicles';
    protected static function booted(): void
    {
        static::addGlobalScope('type', fn (Builder $q) => $q->where('type', static::TYPE));
    }
}
final class Car extends Vehicle { const TYPE = 'car'; }
final class Truck extends Vehicle { const TYPE = 'truck'; }
```

### Soft Deletes with Restore Audit

```php
use Illuminate\Database\Eloquent\SoftDeletes;

final class Document extends Model
{
    use SoftDeletes;

    protected static function booted(): void
    {
        static::restoring(function (self $doc) {
            audit('document.restored', ['id' => $doc->id, 'by' => auth()->id()]);
        });
    }
}
```

### Polymorphic Relations Without UUID Confusion

```php
// Always cast UUID morph keys
Schema::create('comments', function (Blueprint $t) {
    $t->id();
    $t->uuidMorphs('commentable');   // commentable_id (uuid) + commentable_type (string)
    $t->text('body');
});

// In Comment model
protected $casts = ['commentable_id' => 'string'];
```

`uuidMorphs` vs `morphs` chooses the index type. Mixing UUID and bigint primary keys across morphable tables breaks indexing -- pick one strategy and enforce it.

### Subquery Selects (cheap aggregations)

```php
$users = User::query()
    ->addSelect(['last_login_ip' => Login::select('ip')
        ->whereColumn('user_id', 'users.id')
        ->latest()
        ->limit(1)
    ])
    ->withCount(['posts as published_posts_count' => fn ($q) => $q->whereNotNull('published_at')])
    ->get();
```

Single round-trip, no N+1, no `with()` overhead. Read [Eloquent Subqueries by Jonathan Reinink](https://reinink.ca/articles/dynamic-relationships-in-laravel-using-subqueries) before writing complex aggregations.

### Repository Pattern -- Use Sparingly

Repositories add value when:
- You truly need to swap Eloquent for another ORM
- Tests need to fake the data layer without a database
- The domain is complex enough to warrant aggregate boundaries

For typical apps, query scopes + actions are enough. A `UserRepository` that only wraps `User::find()` is cargo cult.

---

## Queue and Job Patterns

### Idempotent Webhook Processor

```php
final class ProcessStripeWebhook implements ShouldQueue, ShouldBeUnique
{
    use Queueable;

    public int $tries = 5;
    public int $uniqueFor = 3600;

    public function __construct(public readonly string $eventId, public readonly array $payload) {}

    public function uniqueId(): string { return $this->eventId; }

    public function handle(): void
    {
        if (WebhookLog::where('event_id', $this->eventId)->exists()) {
            return;     // already processed
        }
        DB::transaction(function () {
            // ... apply effect ...
            WebhookLog::create(['event_id' => $this->eventId, 'processed_at' => now()]);
        });
    }
}
```

`ShouldBeUnique` deduplicates dispatch; the `WebhookLog` row prevents double-apply if the lock expires before the job finishes. Belt and suspenders.

### Job Batching for Fan-Out / Fan-In

```php
$batch = Bus::batch([
    new ResizeImage($id, '320'),
    new ResizeImage($id, '640'),
    new ResizeImage($id, '1280'),
])->then(function (Batch $batch) use ($id) {
    Image::find($id)->update(['variants_ready' => true]);
})->catch(function (Batch $batch, Throwable $e) {
    // notify on first failure
})->name("resize-{$id}")->dispatch();
```

Batches survive deploys, can be canceled, and report progress -- use them for any "N parallel jobs then continue" pattern.

### Backoff Strategy

```php
public function backoff(): array
{
    return [10, 30, 60, 300, 900];   // capped exponential, in seconds
}
```

Per-attempt array beats a single integer. The fifth retry of a flapping external API should not happen 30 seconds after the fourth.

### Worker Safety

Workers are long-lived PHP processes. Mutable static state, in-memory caches, and singletons leak between jobs. Audit before enabling Octane or large `--max-jobs`.

```php
// In a service that does NOT belong on Octane / persistent workers:
class TenantContext {
    private static ?Tenant $current = null;        // BAD on long-lived workers
}
```

Use `app()->forgetInstance()` between jobs or refactor to scoped singletons.

---

## API Design

### Versioning

Three workable strategies:

| Strategy | Routes | Pros | Cons |
|----------|--------|------|------|
| URL prefix | `/api/v1/posts`, `/api/v2/posts` | Trivial to route | Clients must update URLs |
| Header | `Accept: application/vnd.app.v2+json` | Same URL, RESTful | Tooling friction |
| Query param | `/api/posts?api_version=2` | Easy to test | Not cacheable per-version |

URL prefix is the most maintained-friendly default. Use middleware to set the API version on the request and a controller-resolver to dispatch.

### Resources (Transformers)

```php
final class PostResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return [
            'id' => $this->id,
            'title' => $this->title,
            'body' => $this->when($request->boolean('full'), $this->body),
            'author' => new UserResource($this->whenLoaded('author')),
            'comments_count' => $this->whenCounted('comments'),
            'published_at' => $this->published_at?->toIso8601String(),
        ];
    }
}
```

`whenLoaded`, `whenCounted`, `when` are the difference between a clean API and N+1 in production. Use `JsonResource::withoutWrapping()` if your client doesn't want the `data` envelope -- but be consistent across the whole API.

### Pagination

`->cursorPaginate()` for infinite scroll and large datasets. `->paginate()` for "page X of Y" UIs. Avoid `->simplePaginate()` -- it has the cost of paginate without the count.

### Error Format (RFC 7807-ish)

```json
{
  "type": "https://app.example/errors/validation",
  "title": "Validation failed",
  "status": 422,
  "detail": "Email is invalid.",
  "errors": { "email": ["must be a valid email"] }
}
```

Override `App\Exceptions\Handler` (Laravel <= 10) or `bootstrap/app.php` exception hook (11+):

```php
->withExceptions(function (Exceptions $exceptions) {
    $exceptions->render(function (ValidationException $e, Request $request) {
        if ($request->expectsJson()) {
            return response()->json([
                'type' => 'https://app.example/errors/validation',
                'title' => 'Validation failed',
                'status' => 422,
                'errors' => $e->errors(),
            ], 422);
        }
    });
})
```

### OpenAPI

Annotate with `#[OA\...]` attributes via `zircote/swagger-php` or generate from routes via `dedoc/scramble`. Scramble is the lowest-friction option for typical Laravel APIs -- no annotations required, infers from request validation rules and resource definitions.

---

## Multi-Tenant Laravel

Three patterns; pick based on isolation requirements:

| Pattern | Isolation | Cost | When |
|---------|-----------|------|------|
| Single DB, `tenant_id` column | Logical (app-enforced) | Low | SaaS with many small tenants |
| Schema-per-tenant (Postgres) | Strong | Medium | Regulated industries, ~hundreds of tenants |
| Database-per-tenant | Strongest | High | Enterprise customers, residency, ~thousands |

### Single-DB pattern (with global scope)

```php
abstract class TenantScopedModel extends Model
{
    protected static function booted(): void
    {
        static::addGlobalScope('tenant', function (Builder $q) {
            if ($id = app(TenantContext::class)->id()) {
                $q->where('tenant_id', $id);
            }
        });
        static::creating(function (self $m) {
            $m->tenant_id ??= app(TenantContext::class)->id();
        });
    }
}
```

The packages `stancl/tenancy` and `archtechx/tenancy` handle schema/database-per-tenant, including connection switching and migration runners. Don't roll your own for those modes -- there are too many edge cases (queue workers, broadcasting, file storage paths).

---

## Filament Admin Patterns

Filament v3+ is the dominant admin panel for Laravel. Quick rules:

- One **Resource** per Eloquent model. Don't fight the convention.
- **Custom pages** for non-CRUD workflows (reports, dashboards). Don't shoehorn into a Resource.
- **Policies are mandatory** -- Filament respects `can:`, `viewAny`, `view`, etc. Without policies, every admin sees everything.
- **Form components** mirror validation rules. Keep `FormRequest` and Filament forms in sync via a shared `RuleSet`.
- **Tables** -> defer expensive columns with `->deferLoading()`, eager-load relations with `Resource::getEloquentQuery()`.
- **Actions** for bulk operations; queue them via `->action(fn ($records) => DispatchJob::dispatch(...))`.

For multi-panel apps (admin + tenant), separate panels via `FilamentPanelProvider` and namespace resources accordingly.

---

## Frontend Pairing

| Choice | Use when |
|--------|----------|
| **Blade** | Server-rendered, low interactivity, public site / marketing pages |
| **Livewire 3** | Server-rendered with reactivity, internal tools, admin (often with Volt single-file components) |
| **Inertia + Vue/React** | SPA feel without API duplication, complex client state |
| **Pure SPA (Sanctum API)** | Mobile-first, multi-client, separate frontend team |
| **Filament** | Admin panel only |

Mixing Livewire and Inertia in the same surface area is a smell. Pick one per "section" (public site = Blade, app = Inertia, admin = Filament).

---

## Package Authoring

### Skeleton

Use `spatie/package-skeleton-laravel` or `laravel/pail`-style. Required:

```
package/
├── composer.json
├── config/{name}.php
├── database/migrations/...stubs (optional)
├── resources/views/...
├── src/
│   ├── {Name}ServiceProvider.php
│   ├── Facades/...
│   └── ...
└── tests/
```

`composer.json` extra:

```json
{
  "extra": {
    "laravel": {
      "providers": ["Vendor\\Package\\PackageServiceProvider"],
      "aliases": { "Package": "Vendor\\Package\\Facades\\Package" }
    }
  }
}
```

### Service Provider Boilerplate

```php
final class PackageServiceProvider extends ServiceProvider
{
    public function register(): void
    {
        $this->mergeConfigFrom(__DIR__.'/../config/package.php', 'package');
        $this->app->singleton(PackageContract::class, PackageImpl::class);
    }

    public function boot(): void
    {
        if ($this->app->runningInConsole()) {
            $this->publishes([
                __DIR__.'/../config/package.php' => config_path('package.php'),
            ], 'package-config');
            $this->publishes([
                __DIR__.'/../database/migrations' => database_path('migrations'),
            ], 'package-migrations');
        }
        $this->loadMigrationsFrom(__DIR__.'/../database/migrations');
        $this->loadViewsFrom(__DIR__.'/../resources/views', 'package');
    }
}
```

### Testing Packages

Use `orchestra/testbench` -- a stripped Laravel app for package tests:

```php
abstract class TestCase extends \Orchestra\Testbench\TestCase
{
    protected function getPackageProviders($app): array { return [PackageServiceProvider::class]; }
    protected function defineEnvironment($app): void
    {
        $app['config']->set('database.default', 'testing');
    }
}
```

Run tests across PHP and Laravel matrix in CI:

```yaml
# .github/workflows/tests.yml
strategy:
  matrix:
    php: ['8.2', '8.3', '8.4']
    laravel: ['11.*', '12.*']
    exclude:
      - { php: '8.2', laravel: '12.*' }     # check actual support floor
```

---

## Doctrine vs Eloquent

| Dimension | Eloquent | Doctrine ORM |
|-----------|----------|--------------|
| Pattern | Active Record | Data Mapper |
| Coupling to model | Tight (model = persistence) | Loose (POPO entities) |
| Boilerplate | Low | Higher (mapping files / attributes) |
| Identity Map / UnitOfWork | No | Yes |
| Inheritance | STI only | STI + MTI + concrete |
| Bulk performance | Lower (event-heavy) | Higher (batch flush) |
| Default in framework | Laravel | Symfony |

Use Doctrine when:
- Domain model must be persistence-agnostic (DDD-heavy)
- You need true Unit of Work semantics
- You're already on Symfony

Use Eloquent when:
- You're on Laravel and the domain is CRUD-shaped
- Speed-of-development matters more than purity
- Team is unfamiliar with mapper patterns

Mixing both in one app is rare and usually wrong.

---

## Testing Recipes

### Database Strategy

```xml
<!-- phpunit.xml -->
<php>
    <env name="DB_CONNECTION" value="sqlite"/>
    <env name="DB_DATABASE" value=":memory:"/>
</php>
```

SQLite in-memory is fastest but diverges from MySQL/Postgres on:
- JSON column behavior
- Full-text search
- Window functions (older versions)
- Foreign key default enforcement

For features that depend on these, run a parallel CI job with the real engine. Cover both with the same test suite -- if you're branching on `getDriverName()` you're testing the wrong thing.

### Snapshot Testing

`spatie/phpunit-snapshot-assertions` for stable JSON / HTML output:

```php
$this->assertMatchesJsonSnapshot($response->json());
```

First run writes a snapshot file; subsequent runs diff. Commit snapshots. Update with `--update-snapshots`.

### HTTP Mocking

```php
Http::preventStrayRequests();   // any unfaked request throws

Http::fake([
    'api.stripe.com/*' => Http::response(['id' => 'cus_123'], 200),
    'api.example.com/users/*' => Http::sequence()
        ->push(['ok' => true])
        ->push([], 500)         // second call fails
        ->whenEmpty(Http::response(['exhausted' => true], 410)),
]);

// Verify
Http::assertSent(fn (Request $r) =>
    $r->url() === 'https://api.stripe.com/v1/customers'
    && $r['email'] === 'test@example.com'
);
```

`preventStrayRequests` should be on by default in `TestCase::setUp()`. Tests that hit live APIs are flaky tests.

---

## Deployment Templates

### Dockerfile (PHP-FPM + nginx, multi-stage)

```dockerfile
# syntax=docker/dockerfile:1.7
FROM composer:2 AS vendor
WORKDIR /app
COPY composer.json composer.lock ./
RUN composer install --no-dev --no-scripts --no-autoloader --prefer-dist
COPY . .
RUN composer dump-autoload --classmap-authoritative --optimize

FROM php:8.3-fpm-alpine AS app
RUN apk add --no-cache icu-dev oniguruma-dev libzip-dev postgresql-dev \
    && docker-php-ext-install -j$(nproc) intl pdo_pgsql opcache zip \
    && pecl install redis && docker-php-ext-enable redis
COPY --from=mlocati/php-extension-installer /usr/bin/install-php-extensions /usr/local/bin/
COPY docker/php.ini $PHP_INI_DIR/conf.d/zz-app.ini
COPY docker/php-fpm.conf /usr/local/etc/php-fpm.d/zz-app.conf
WORKDIR /var/www
COPY --from=vendor --chown=www-data:www-data /app /var/www
RUN php artisan optimize
USER www-data
EXPOSE 9000
CMD ["php-fpm"]
```

`docker/php.ini` minimum:

```ini
opcache.enable=1
opcache.memory_consumption=256
opcache.interned_strings_buffer=16
opcache.max_accelerated_files=10000
opcache.validate_timestamps=0
opcache.preload=/var/www/preload.php
opcache.preload_user=www-data
realpath_cache_size=4096K
realpath_cache_ttl=600
```

### FrankenPHP (Laravel 12 default)

```dockerfile
FROM dunglas/frankenphp:1-php8.3-alpine
WORKDIR /app
COPY --chown=www-data . .
RUN install-php-extensions intl pdo_pgsql redis opcache \
    && composer install --no-dev --classmap-authoritative \
    && php artisan optimize
ENV SERVER_NAME=:8080
CMD ["frankenphp", "php-server", "--root", "public/", "--listen", ":8080"]
```

Single-binary, HTTP/3, persistent workers via Octane. Lower ops complexity than nginx + php-fpm + Octane combos.

### Horizon Supervisord

```ini
[program:horizon]
process_name=%(program_name)s
command=php /var/www/artisan horizon
autostart=true
autorestart=true
user=www-data
redirect_stderr=true
stdout_logfile=/var/www/storage/logs/horizon.log
stopwaitsecs=3600
```

`stopwaitsecs` larger than the longest job is critical -- without it, Horizon kills mid-flight jobs on deploy.

### Scheduler

```cron
* * * * * www-data cd /var/www && php artisan schedule:run >> /dev/null 2>&1
```

Or run `php artisan schedule:work` as a long-lived process under supervisord -- avoids cron timezone drift in containers.

---

## Healing Legacy PHP

This pairs with `skills/healing.md`. Friction-as-semantics for PHP specifically:

| Friction | Likely meaning | Verify with |
|----------|----------------|-------------|
| `@` suppression near a function call | The function emits warnings the original author tolerated | Check error_log for that function during a normal run |
| `if (function_exists('mb_strlen'))` | Codebase predates PHP 5.3 mbstring requirement | grep for similar checks; consolidate into one bootstrap |
| `register_globals` reliance | Pre-PHP 5.4 code | Run with `error_reporting=E_ALL` and capture every undefined variable |
| `mysql_*` functions | Pre-PHP 7 | Add a characterization test for every query before swapping to PDO |
| `magic_quotes_gpc` reversal (`stripslashes`) | Code expected magic quotes, has been off since PHP 5.4 | Diff output before/after removing |
| Custom `__autoload` | Pre-Composer | Map class -> file before swapping to PSR-4 |
| `&$ref` parameters everywhere | Pre-objects, pass-by-reference idioms | Tests must verify mutation semantics, not just return values |
| Sessions in custom save handlers | Multi-server stickiness or DB persistence | Test concurrent session writes before refactoring |

Modernization order (incremental, low-risk first):

1. **Add Composer autoload alongside the existing autoloader.** Don't remove the legacy autoloader yet.
2. **Add PHPUnit and characterization tests** for the ten most-used user paths (Feathers).
3. **Wrap `mysql_*` calls** behind a `LegacyDb` adapter that preserves the result-resource semantics. Swap to PDO inside the adapter.
4. **Add `declare(strict_types=1)`** to one new file at a time. Never add it retroactively to old files in a single commit.
5. **Run Rector** with the `LevelSetList::UP_TO_PHP_82` set, but commit each rector rule's diff separately. `composer.json` will need `"php": ">=5.6"` initially -- raise floor in lockstep with deployments.
6. **Replace `extract($_REQUEST)`** with explicit input handling. Each call site is a separate PR.
7. Only after the above: introduce a framework (Laravel, Symfony) for new modules behind a strangler-fig facade.

The temptation to "just rewrite in Laravel" loses 80% of the time -- it discards undocumented business rules. The `loki heal` workflow exists to prevent this.

---

## Cross-References

- `skills/php.md` -- the slim PHP module
- `skills/laravel.md` -- the slim Laravel module
- `skills/healing.md` -- legacy modernization workflow
- `skills/quality-gates.md` -- where Larastan/PHPStan plug into Gate 2
- `skills/testing.md` -- mandatory test rules (no internal mocks, etc.)
- `references/legacy-healing-patterns.md` -- broader legacy patterns including PHP
