# Laravel Development

Framework-specific patterns for Laravel 11.x and 12.x. Load **alongside `skills/php.md`** -- this module assumes the PHP fundamentals there (strict types, PSR-4, Pest, PHPStan).

## Research Foundation

| Source | Key Contribution | Citation |
|--------|-----------------|----------|
| Laravel Docs | Canonical reference for routing, Eloquent, queues, Sanctum | [laravel.com/docs](https://laravel.com/docs) |
| Spatie Guidelines | Conventions used across the largest Laravel package author | [spatie.be/guidelines/laravel-php](https://spatie.be/guidelines/laravel-php) |
| Larastan | PHPStan extension that understands facades, Eloquent, container | [github.com/larastan/larastan](https://github.com/larastan/larastan) |
| Laravel Pint | Opinionated PHP CS Fixer wrapper, ships with framework | [laravel.com/docs/pint](https://laravel.com/docs/pint) |
| Pest Laravel Plugin | `actingAs()`, `assertDatabaseHas`, HTTP tests | [pestphp.com/docs/plugins/laravel](https://pestphp.com/docs/plugins/laravel) |
| Laravel Octane | Persistent workers (Swoole, FrankenPHP, RoadRunner) | [laravel.com/docs/octane](https://laravel.com/docs/octane) |
| OWASP ASVS | Mapped to Laravel auth, sessions, CSRF, headers | [owasp.org/www-project-application-security-verification-standard](https://owasp.org/www-project-application-security-verification-standard/) |

---

## When to Load This Module

- Working on a Laravel application or package
- Reviewing a PR that touches Eloquent, queues, broadcasting, or Blade
- Building APIs with Sanctum, Passport, or Fortify
- Setting up Octane / horizon / scheduler in production
- Always pair with `skills/php.md`

---

## Version Targets

| Laravel | PHP min | Status (May 2026) | Notes |
|---------|---------|-------------------|-------|
| 12.x | 8.2 | LTS-style maintenance window | Default for greenfield. |
| 11.x | 8.2 | Bugfix until Sep 2026 | Acceptable. Streamlined skeleton (no `app/Http/Kernel.php`). |
| 10.x | 8.1 | Security only | Migrate. |
| <= 9 | 8.0 | Unsupported | Heal (`skills/healing.md`). |

`composer.json` floor for new apps:

```json
{
  "require": {
    "php": "^8.3",
    "laravel/framework": "^12.0"
  }
}
```

---

## Project Layout (Laravel 11/12 streamlined skeleton)

Laravel 11 collapsed kernels and middleware groups into `bootstrap/app.php`. New code follows that shape:

```
app/
├── Console/Commands/
├── Http/
│   ├── Controllers/         # Thin: validate -> dispatch action -> respond
│   ├── Middleware/
│   ├── Requests/            # FormRequest validation
│   └── Resources/           # API transformers
├── Models/
├── Actions/                 # Single-purpose business logic (preferred)
├── Services/                # Stateful collaborators (HTTP clients, etc.)
├── Jobs/                    # Queueable units of work
├── Events/ + Listeners/
├── Policies/                # Authorization
├── Providers/               # AppServiceProvider, others added intentionally
└── Exceptions/              # Custom domain exceptions
bootstrap/app.php            # Kernel, middleware, exceptions registered here
config/                      # Per-domain config; env() ONLY here
database/
├── migrations/
├── factories/
└── seeders/
routes/
├── web.php
├── api.php                  # Add via withRouting() in bootstrap/app.php
├── console.php              # Scheduled tasks live here
└── channels.php
tests/
├── Feature/                 # HTTP, console, queue tests
└── Unit/                    # Pure PHP, no framework boot
```

**Action classes** (Spatie pattern) keep controllers under 10 lines:

```php
final class RegisterUser
{
    public function __construct(private readonly Hasher $hasher) {}

    public function __invoke(RegisterUserData $data): User
    {
        return DB::transaction(function () use ($data) {
            $user = User::create([
                'email' => $data->email,
                'password' => $this->hasher->make($data->password),
            ]);
            event(new UserRegistered($user));
            return $user;
        });
    }
}
```

---

## Eloquent: The Rules That Save You

### Always declare `$fillable` or `$guarded`

```php
final class Post extends Model
{
    protected $fillable = ['title', 'body', 'author_id'];

    // Cast EVERY non-primitive column. Eloquent does not infer.
    protected function casts(): array
    {
        return [
            'published_at' => 'datetime',
            'metadata' => 'array',
            'status' => PostStatus::class,
            'is_featured' => 'boolean',
        ];
    }
}
```

`protected $guarded = []` (mass-assigning everything) is acceptable only when 100% of input flows through a `FormRequest::validated()` call. Otherwise it is a CVE waiting to happen.

### Strict mode in development

In `AppServiceProvider::boot()`:

```php
public function boot(): void
{
    Model::shouldBeStrict(! app()->isProduction());
    DB::prohibitDestructiveCommands(app()->isProduction());
}
```

This makes lazy loading, missing attributes, and silent attribute discarding throw exceptions in dev/test -- the three most common Eloquent footguns. Keep it on in CI.

### Eager loading (kill N+1 before they ship)

```php
// Bad: 1 + N queries
$posts = Post::all();
foreach ($posts as $post) { echo $post->author->name; }

// Good
$posts = Post::with('author:id,name')->get();

// Better: prevent N+1 from being possible
Model::preventLazyLoading(! app()->isProduction());
```

Use the **Laravel Debugbar** or **Telescope** in dev; `preventLazyLoading()` in test/CI is the durable fix.

### Query scopes for reusable filters

```php
final class Post extends Model
{
    #[Scope]
    protected function published(Builder $query): void
    {
        $query->whereNotNull('published_at')->where('published_at', '<=', now());
    }
}

// Usage: Post::published()->latest()->paginate();
```

### Avoid Eloquent for bulk writes

```php
// 10,000 rows? Don't iterate models.
DB::table('events')->insert($rows);                 // No events fired
Post::query()->where(...)->update(['status' => 1]); // No events fired -- be deliberate
```

If you need model events on bulk operations, use `chunkById()` -- not `chunk()`. `chunk()` skips records when the where clause matches the column you are updating.

### Relationships type-hinted (Larastan likes this)

```php
/** @return BelongsTo<User, Post> */
public function author(): BelongsTo { return $this->belongsTo(User::class); }

/** @return HasMany<Comment> */
public function comments(): HasMany { return $this->hasMany(Comment::class); }
```

---

## Validation: FormRequests, Always

```php
final class StorePostRequest extends FormRequest
{
    public function authorize(): bool
    {
        return $this->user()->can('create', Post::class);
    }

    public function rules(): array
    {
        return [
            'title' => ['required', 'string', 'max:200'],
            'body'  => ['required', 'string', 'min:10'],
            'tags'  => ['array', 'max:10'],
            'tags.*' => ['string', 'distinct', 'max:30'],
            'status' => ['required', new Enum(PostStatus::class)],
        ];
    }

    public function toData(): StorePostData
    {
        return StorePostData::from($this->validated());
    }
}
```

Rules:
- One `FormRequest` per route. Authorization lives in `authorize()`, not the controller.
- Use **typed DTOs** (`spatie/laravel-data` or hand-rolled) to pass validated data into actions/services.
- Custom rules go in `app/Rules/`, are invokable, and have unit tests.
- Never read `$request->input(...)` inside business logic. Inject the DTO.

---

## Routing

```php
// routes/api.php
Route::middleware(['auth:sanctum', 'throttle:api'])->group(function () {
    Route::apiResource('posts', PostController::class);
    Route::post('posts/{post}/publish', PublishPostController::class)
        ->middleware('can:publish,post');
});
```

- Use **route-model binding** (`{post}`) and let policies handle authorization via `can:` middleware.
- Single-action invokable controllers (`__invoke`) for non-CRUD endpoints. Keeps URLs and class names parallel.
- Group by middleware or prefix, not by entity. Avoid 5-level nested groups.
- Run `php artisan route:cache` in production. It is incompatible with closures in routes -- make every handler a controller.

---

## Authorization: Policies, Not Inline Checks

```php
final class PostPolicy
{
    public function update(User $user, Post $post): bool
    {
        return $user->id === $post->author_id || $user->is_admin;
    }
}
```

```php
// Controller
$this->authorize('update', $post);

// Blade
@can('update', $post) ... @endcan

// Route middleware
->middleware('can:update,post')
```

`Gate::before()` for super-admins, `Gate::after()` for audit logging. Never `if ($user->id === ...)` in a controller -- it is invisible to tests and reviews.

---

## Authentication

| Use case | Choice |
|----------|--------|
| First-party SPA on the same domain | **Sanctum (cookie/CSRF mode)** |
| Mobile / third-party API tokens | **Sanctum (token mode)** with abilities |
| OAuth2 server (you issue tokens to other apps) | **Passport** |
| Server-rendered + login UI scaffolding | **Breeze** (minimal) or **Jetstream** (with teams/2FA) |
| Headless auth backend (custom UI) | **Fortify** |
| WebAuthn / passkeys / SSO | Add **laragear/webauthn** or **socialite** + Fortify |

Sanctum SPA mode requires `SESSION_DOMAIN`, `SANCTUM_STATEFUL_DOMAINS`, and `withCredentials: true` on the client. Token mode does not -- pick deliberately and document.

---

## Queues, Jobs, and Horizon

```php
final class ProcessUpload implements ShouldQueue
{
    use Queueable;

    public int $tries = 3;
    public int $backoff = 30;             // seconds; or array for exponential
    public int $timeout = 120;
    public bool $deleteWhenMissingModels = true;

    public function __construct(public readonly Upload $upload) {}

    public function handle(VirusScanner $scanner): void { /* ... */ }

    public function uniqueId(): string { return (string) $this->upload->id; }
}
```

Rules:
- Pass **only IDs or small DTOs** through the constructor. Don't serialize entire models -- they get reloaded on dispatch with stale data.
- Idempotent `handle()`. Retries happen. Use `ShouldBeUnique` or DB constraints to prevent double-processing.
- Heavy I/O => Redis queue + Horizon. Filesystem driver is for tests.
- `php artisan queue:work --max-time=3600` (or supervisord) so workers recycle and pick up new code.
- Tag jobs with `WithoutOverlapping`, `RateLimited`, or `ThrottlesExceptions` middleware where relevant.

`config/horizon.php` minimum: separate supervisor per queue, `balance: auto`, alert on `wait` thresholds.

---

## Events, Listeners, and Domain Events

```php
final class UserRegistered
{
    public function __construct(public readonly User $user) {}
}

final class SendWelcomeEmail implements ShouldQueue
{
    public function handle(UserRegistered $event): void { /* ... */ }
}
```

- Listeners that touch I/O implement `ShouldQueue`. Sync listeners couple the originating request to the side effect.
- Avoid **model events** (`saving`, `created`, etc.) for non-trivial logic. They fire on every code path including factories, seeds, tinker -- and are skipped on bulk operations. Prefer explicit `event(new ...)` from actions.

---

## Configuration and Environment

**Rule:** `env()` is called only inside `config/*.php` files. Anywhere else it returns `null` once `php artisan config:cache` runs in production.

```php
// config/services.php
return [
    'stripe' => [
        'key' => env('STRIPE_KEY'),
        'webhook_secret' => env('STRIPE_WEBHOOK_SECRET'),
    ],
];

// In code
config('services.stripe.key');
```

`.env` is never committed. `.env.example` is, and lists every required key. The `AppServiceProvider::register()` validates required config keys exist on boot:

```php
foreach (['services.stripe.key', 'app.url'] as $key) {
    throw_unless(config($key), new RuntimeException("Missing config: {$key}"));
}
```

---

## Testing Laravel

Use **Pest with the Laravel plugin**.

```php
// tests/Feature/PostApiTest.php
use App\Models\{User, Post};

it('lists only published posts to anonymous users', function () {
    Post::factory()->published()->count(3)->create();
    Post::factory()->draft()->count(2)->create();

    $this->getJson('/api/posts')
        ->assertOk()
        ->assertJsonCount(3, 'data');
});

it('forbids non-authors from updating', function () {
    $post = Post::factory()->create();
    $other = User::factory()->create();

    $this->actingAs($other)
        ->patchJson("/api/posts/{$post->id}", ['title' => 'x'])
        ->assertForbidden();
});
```

Conventions:
- `RefreshDatabase` on all DB tests. SQLite in-memory for speed (set `DB_CONNECTION=sqlite, DB_DATABASE=:memory:` in `phpunit.xml`).
- One factory per model with realistic defaults; states for variants (`->published()`, `->admin()`).
- `Http::fake()` for outbound HTTP, `Queue::fake()`, `Event::fake()`, `Notification::fake()`, `Storage::fake('s3')`. Verify what was sent, not just that the call happened.
- Never seed real Stripe / Twilio / external services from tests.
- Run `php artisan test --parallel` -- factories must avoid hardcoded unique values.

### Larastan (Laravel-aware PHPStan)

`phpstan.neon`:

```neon
includes:
    - vendor/larastan/larastan/extension.neon
parameters:
    level: 8
    paths: [app, config, database, routes, tests]
    checkMissingIterableValueType: true
```

Larastan understands `User::find($id)` returns `User|null`, `factory()` returns the model type, query builder generics, etc. Without it, PHPStan flags hundreds of false positives on idiomatic Laravel.

---

## Pint (Code Style)

Ships with Laravel. Zero config required:

```bash
vendor/bin/pint --test    # CI mode
vendor/bin/pint           # autofix
```

Override only if necessary:

```json
// pint.json
{
  "preset": "laravel",
  "rules": { "declare_strict_types": true, "strict_comparison": true }
}
```

---

## Performance

### Octane

For high-RPS APIs, run on **FrankenPHP** (default in Laravel 12) or **Swoole**. State leaks across requests -- ban static mutable state, use the `app()->instance()` reset hooks. Audit packages for `ShouldNotPersist` issues before flipping production.

```bash
php artisan octane:start --server=frankenphp --workers=auto --task-workers=auto
```

### Caching the right things

| Cacheable | TTL | Notes |
|-----------|-----|-------|
| Route definitions | until deploy | `route:cache` |
| Config | until deploy | `config:cache` (kills `env()` outside config -- expected) |
| Views | until deploy | `view:cache` |
| Events | until deploy | `event:cache` |
| Computed query results | minutes-hours | `Cache::remember()` keyed by inputs |
| Per-user dashboard data | 30-300s | Tag-based invalidation |

`php artisan optimize` runs all of `route:cache`, `config:cache`, `event:cache`, `view:cache` together. Run on every deploy. Run `optimize:clear` first if a deploy fails midway.

### Database

- Use `ds()` or Telescope to find slow queries in dev.
- `php artisan db:show` for index audit.
- Long migrations on big tables -> use `pt-online-schema-change` or `gh-ost`, not `php artisan migrate` directly.
- `chunkById` for backfills, never `chunk`.

---

## Security Checklist (Laravel-specific)

| Item | Where |
|------|-------|
| `APP_KEY` is set, 32 bytes, never committed | `.env` |
| `APP_DEBUG=false` in production | `.env` |
| HTTPS forced | `URL::forceScheme('https')` in `AppServiceProvider` behind `app()->isProduction()` |
| Trusted proxies configured | `bootstrap/app.php` `->withMiddleware()` |
| CSRF on every state-changing web route | default; never `VerifyCsrfToken::$except` without justification |
| Sanctum `stateful` domains restricted | `config/sanctum.php` |
| Rate limiting on auth, search, expensive endpoints | `RateLimiter::for(...)` in `AppServiceProvider::boot` |
| Cookies `Secure`, `HttpOnly`, `SameSite=Lax` | `config/session.php` |
| CSP and security headers | `spatie/laravel-csp` or middleware |
| File uploads validated by mime AND extension AND size | `mimes:jpg,png \| max:5120` |
| User-uploaded files served from non-public disk | `Storage::disk('s3')->temporaryUrl()` |
| Mass-assignment guarded (`$fillable`) | every model |
| Eloquent strict mode in non-prod | `Model::shouldBeStrict()` |
| Hash signing for sensitive URLs | `URL::signedRoute(...)` |
| Audit log for admin actions | event listener -> `audit_logs` table |

---

## Deployment Workflow

```bash
# Standard zero-downtime deploy (cap-style)
php artisan down --refresh=15 --secret="$DEPLOY_SECRET"
composer install --no-dev --classmap-authoritative --prefer-dist
php artisan migrate --force
php artisan optimize
php artisan event:cache
php artisan queue:restart        # signals workers to restart on next loop
php artisan up
```

Octane variant:

```bash
php artisan octane:reload         # graceful worker recycle
```

Never run `php artisan migrate:fresh` or `db:seed` in production. Block them at the policy layer:

```php
// AppServiceProvider::boot()
DB::prohibitDestructiveCommands(app()->isProduction());
```

---

## Common Anti-Patterns to Reject

| Anti-pattern | Why | Fix |
|--------------|-----|-----|
| Business logic in controllers | Untestable in isolation | Extract to action class |
| `Model::all()` then `->filter()` in PHP | Loads entire table | `where()` in DB |
| `with('relation')` after `->get()` | Already lazy-loaded | Eager-load before fetching |
| `Cache::remember` keyed by `$request->all()` | Cache key explosion / poisoning | Allowlist input keys |
| `env()` outside `config/` | Returns `null` in prod (config:cache) | `config('...')` |
| Service-locator facades in domain code | Hidden dependency, untestable | Inject contract via constructor |
| `Log::info($request->all())` | PII / token leakage | Whitelist fields, scrub secrets |
| Synchronous external HTTP in controllers | Latency + cascading failures | Dispatch a job |
| Closure-based routes in production | Breaks `route:cache` | Controller class |
| Trusting `$user->id` without auth middleware | Unauthenticated bypass | `auth` middleware, then policy |

---

## Integration with Other Skills

| Skill | Interaction |
|-------|-------------|
| `skills/php.md` | Required companion -- PHP fundamentals, Composer, PHPStan baseline |
| `skills/quality-gates.md` | Larastan in Gate 2; Pest in Gate 7 (coverage) |
| `skills/testing.md` | Mandatory testing rules apply; HTTP + queue + event fakes are boundary mocks |
| `skills/healing.md` | Laravel <= 9 / PHP <= 8.0 are healing targets |
| `skills/production.md` | Octane + Horizon + scheduler in deployment runbook |
| `skills/parallel-workflows.md` | Run frontend (Inertia/Livewire/Blade) and backend (API) in parallel worktrees |
| `references/php-laravel-patterns.md` | Recipes: multi-tenant, package authoring, Filament admin, deployment templates |

---

## Quick Reference

```bash
# New Laravel app
composer create-project laravel/laravel my-app
cd my-app && php artisan key:generate

# Generate scaffolding
php artisan make:model Post -mfs       # migration + factory + seeder
php artisan make:request StorePostRequest
php artisan make:policy PostPolicy --model=Post
php artisan make:job ProcessUpload
php artisan make:event UserRegistered
php artisan make:listener SendWelcomeEmail --queued --event=UserRegistered

# Inspection
php artisan route:list --columns=method,uri,name,middleware
php artisan model:show Post
php artisan db:show
php artisan about

# Quality
vendor/bin/pint --test
vendor/bin/phpstan analyse
php artisan test --parallel --coverage --min=80

# Production deploy
php artisan optimize && php artisan migrate --force && php artisan queue:restart
```
