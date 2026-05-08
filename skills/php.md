# PHP Development

Modern PHP (8.1+) development patterns for Loki Mode. Covers language features, PSR standards, Composer workflow, testing, static analysis, and security primitives that apply across all PHP frameworks.

## Research Foundation

| Source | Key Contribution | Citation |
|--------|-----------------|----------|
| PHP-FIG | Interoperability standards (PSR-1/4/7/12/15/18) | [php-fig.org](https://www.php-fig.org/psr/) |
| PHP RFC | Language evolution (8.0 union types, 8.1 enums/readonly, 8.2 readonly classes, 8.3 typed const, 8.4 property hooks) | [wiki.php.net/rfc](https://wiki.php.net/rfc) |
| Composer | Dependency manager and PSR-4 autoloader | [getcomposer.org](https://getcomposer.org/) |
| PHPStan / Psalm | Static analysis with progressive levels (0-9, max) | [phpstan.org](https://phpstan.org/), [psalm.dev](https://psalm.dev/) |
| Pest / PHPUnit | Modern testing frameworks | [pestphp.com](https://pestphp.com/), [phpunit.de](https://phpunit.de/) |
| Roave SecurityAdvisories | CVE prevention via composer require constraints | [github.com/Roave/SecurityAdvisories](https://github.com/Roave/SecurityAdvisories) |
| OWASP PHP | Top 10 PHP-specific risks (injection, deserialization, XXE) | [owasp.org/www-project-php-security-cheat-sheet](https://cheatsheetseries.owasp.org/cheatsheets/PHP_Configuration_Cheat_Sheet.html) |

---

## When to Load This Module

- Writing or reviewing PHP code (any framework or vanilla)
- Creating Composer packages or libraries
- PSR-compliant interoperable code
- Static analysis or type system work (PHPStan/Psalm)
- PHP-specific security review (deserialization, type juggling, includes)
- Pair with `skills/laravel.md` when working on Laravel projects

---

## PHP Version Targets

| Version | Status (May 2026) | When to Use |
|---------|-------------------|-------------|
| 8.4 | Active support | Default for greenfield. Property hooks, asymmetric visibility, `new` in initializers without parens. |
| 8.3 | Active support | Production-safe baseline. Typed class constants, `#[Override]`, deep clone of readonly. |
| 8.2 | Security-only | Acceptable if hosting is constrained. Readonly classes, DNF types. |
| 8.1 | EOL Nov 2025 | Migrate now. Enums, readonly props, never type, first-class callables. |
| 8.0 / 7.x | Unsupported | Healing-mode only. Treat as legacy (see `skills/healing.md`). |

**Pin the version explicitly** in `composer.json` so CI matches production:

```json
{
  "require": { "php": "^8.3" },
  "config": { "platform": { "php": "8.3.10" } }
}
```

---

## Modern Language Features (Use These)

### Typed properties and constructor promotion

```php
final class Money
{
    public function __construct(
        public readonly int $amount,
        public readonly string $currency,
    ) {}
}
```

Rules:
- Prefer `readonly` for value objects. Mutation requires `with*()` methods that return new instances.
- Mark classes `final` unless designed for inheritance. Open inheritance is a public API contract.
- Use constructor promotion for DTOs and value objects. Reduces 3 lines per property to 1.

### Enums (8.1+)

```php
enum OrderStatus: string
{
    case Pending = 'pending';
    case Paid = 'paid';
    case Shipped = 'shipped';
    case Cancelled = 'cancelled';

    public function isTerminal(): bool
    {
        return match ($this) {
            self::Shipped, self::Cancelled => true,
            self::Pending, self::Paid => false,
        };
    }
}
```

Use backed enums for persistence (DB columns, JSON). Pure enums for in-memory state machines. The `match` arms must be exhaustive -- PHPStan level 5+ will flag missing cases.

### Match expressions over switch

`match` is strict-typed (`===`), expression-valued, and exhaustive when used with enums. `switch` is a code smell in new code -- replace it.

### First-class callable syntax

```php
$ids = array_map($user->id(...), $users);   // 8.1+
```

### Never, void, and union/intersection types

```php
function abort(string $reason): never { throw new RuntimeException($reason); }

function handle(Request&LoggerAware $request): Response { /* ... */ }
```

### Attributes for metadata

```php
#[Route('/users/{id}', methods: ['GET'])]
#[Cacheable(ttl: 300)]
public function show(int $id): UserResource { /* ... */ }
```

Use attributes for routing, validation, ORM mapping, DI. Avoid annotations in docblocks -- they are not type-checked.

---

## Anti-Patterns (Reject in Review)

| Anti-pattern | Why it's wrong | Fix |
|--------------|----------------|-----|
| `extract($_POST)` | Variable injection, untyped flow | Explicit `$request->input('field')` |
| `==` / `!=` | Type juggling: `'1abc' == 1` is true | Always `===` / `!==` |
| `@` error suppression | Hides bugs, slows runtime | Try/catch typed exceptions |
| `eval()` / `create_function` | Arbitrary code execution | Closures, factories |
| `unserialize($_GET[...])` | RCE via gadget chains | JSON, or `allowed_classes` allowlist |
| `mysql_*` (PHP 5 era) | Injection-prone, removed | PDO with prepared statements |
| `include $_GET['page']` | LFI/RFI | Allowlist + match expression |
| `mt_rand()` for tokens | Not CSPRNG | `random_bytes()` / `random_int()` |
| `md5()` / `sha1()` for passwords | Fast = brute-forceable | `password_hash(PASSWORD_BCRYPT)` |
| Static service locators | Untestable, hidden deps | Constructor injection |
| Mixed return types without union | `mixed` is a code smell | Explicit union or sum type |

---

## Project Structure (PSR-4)

```
.
├── composer.json
├── composer.lock
├── phpstan.neon
├── phpunit.xml (or pest.xml)
├── .php-cs-fixer.dist.php
├── src/                  # PSR-4 autoloaded application code
│   └── {Namespace}/
├── tests/
│   ├── Unit/
│   ├── Feature/
│   └── Integration/
├── bin/                  # Executable scripts
├── public/               # Web root (only entrypoint exposed)
└── vendor/               # Composer-managed, .gitignore'd
```

`composer.json` autoload block:

```json
{
  "autoload": { "psr-4": { "App\\": "src/" } },
  "autoload-dev": { "psr-4": { "App\\Tests\\": "tests/" } }
}
```

Run `composer dump-autoload -o` after adding new directories. Use `--classmap-authoritative` in production builds.

---

## Composer Discipline

```bash
# Install with the lockfile (production)
composer install --no-dev --prefer-dist --classmap-authoritative --no-interaction

# Update one package, regenerate lock for that package only
composer update vendor/package --with-dependencies

# Audit installed packages against advisory DB
composer audit

# Why is this package installed?
composer why vendor/package
composer why-not vendor/package ^2.0
```

**Mandatory dependencies for serious projects:**

```json
{
  "require": {
    "roave/security-advisories": "dev-latest"
  },
  "require-dev": {
    "phpstan/phpstan": "^2.0",
    "friendsofphp/php-cs-fixer": "^3.0",
    "pestphp/pest": "^3.0",
    "rector/rector": "^2.0"
  }
}
```

`roave/security-advisories` is a metapackage that prevents `composer install` from resolving any version with a known CVE. It is the single highest-leverage line in `composer.json`.

---

## Static Analysis

PHPStan or Psalm. Pick one and commit; running both produces conflicting findings.

**phpstan.neon (recommended baseline):**

```neon
parameters:
    level: 8                  # 0-9 + max. Start at 5 on legacy, raise weekly.
    paths:
        - src
        - tests
    excludePaths:
        - src/Generated
    treatPhpDocTypesAsCertain: false
    reportUnmatchedIgnoredErrors: true
```

Workflow:
1. New project -> start at level 8 or max
2. Existing codebase -> set to current passing level, generate baseline (`phpstan analyse --generate-baseline`), then raise level by one and burn down
3. Block CI on regressions; do not edit the baseline by hand

**Type docblock + native type combo:**

```php
/** @return list<User> */
public function active(): array { /* ... */ }
```

Generic-style docblocks (`list<T>`, `array<K, V>`, `Collection<int, User>`) give PHPStan/Psalm what native types cannot express. Match them to PHPDoc tags PHPStan understands -- not Doctrine annotations.

---

## Code Style

PSR-12 is the floor. Use **PHP CS Fixer** (more rules, faster) or **PHP_CodeSniffer** (incumbent).

`.php-cs-fixer.dist.php` minimum:

```php
return (new PhpCsFixer\Config())
    ->setRules([
        '@PSR12' => true,
        '@PHP83Migration' => true,
        'declare_strict_types' => true,
        'strict_param' => true,
        'strict_comparison' => true,
        'native_function_invocation' => ['include' => ['@compiler_optimized']],
        'ordered_imports' => ['sort_algorithm' => 'alpha'],
    ])
    ->setFinder(PhpCsFixer\Finder::create()->in(['src', 'tests']));
```

**`declare(strict_types=1);` at the top of every PHP file.** Without it, scalar parameters silently coerce -- the same type-juggling problems `===` is meant to prevent.

---

## Testing

Default to **Pest** for new projects (cleaner DSL, good defaults). PHPUnit if the team is already on it.

### Pest example

```php
// tests/Unit/MoneyTest.php
test('rejects negative amounts', function () {
    expect(fn () => new Money(-1, 'USD'))->toThrow(InvalidArgumentException::class);
});

test('adds money in same currency', function () {
    $sum = (new Money(100, 'USD'))->plus(new Money(50, 'USD'));
    expect($sum->amount)->toBe(150);
});

it('refuses cross-currency addition', function () {
    (new Money(1, 'USD'))->plus(new Money(1, 'EUR'));
})->throws(CurrencyMismatchException::class);
```

### Test rules (mirror `skills/testing.md`)

1. Tests call REAL code with REAL assertions. No tautologies.
2. Mock only at boundaries: HTTP, DB, filesystem, third-party SDKs. **Never mock your own classes.**
3. Use `$this->createStub()` for query-only doubles, `createMock()` only when you need to verify call expectations.
4. Avoid `setAccessible(true)` / reflection in tests. If a private method needs testing, the design is wrong.
5. One behavior per test. The test name describes the behavior.

### Coverage

```bash
# pcov is 10x faster than xdebug for coverage
pecl install pcov
XDEBUG_MODE=off php -d pcov.enabled=1 vendor/bin/pest --coverage --min=80
```

Targets: 80% line coverage minimum, 100% on domain models and critical paths.

### Mutation testing

Run **Infection** before tagging a release. It mutates source code and re-runs tests. If tests still pass, they were not actually testing that line.

```bash
vendor/bin/infection --min-msi=70 --min-covered-msi=80 --threads=max
```

MSI (Mutation Score Indicator) below 70% means coverage numbers are lying.

---

## Security Essentials

### Passwords

```php
$hash = password_hash($password, PASSWORD_BCRYPT, ['cost' => 12]);
if (password_verify($input, $hash)) { /* ... */ }
if (password_needs_rehash($hash, PASSWORD_BCRYPT, ['cost' => 12])) {
    // re-hash with new cost on next login
}
```

Never write your own hashing. Bcrypt cost 12 in 2026 is ~250ms; tune until login is 200-300ms on your hardware.

### Random tokens

```php
$token = bin2hex(random_bytes(32));   // 64-char hex token
$pin = random_int(100000, 999999);    // 6-digit PIN
```

`mt_rand`, `rand`, `uniqid` are not CSPRNGs. `random_bytes` is.

### SQL: prepared statements only

```php
$stmt = $pdo->prepare('SELECT * FROM users WHERE email = :email');
$stmt->execute(['email' => $email]);
```

String concatenation into SQL is a hard fail in code review. No exceptions for "internal" queries.

### Output escaping

| Sink | Escape with |
|------|-------------|
| HTML body | `htmlspecialchars($s, ENT_QUOTES \| ENT_SUBSTITUTE, 'UTF-8')` |
| HTML attribute | Same as above, always quote attributes |
| JavaScript | `json_encode($s, JSON_HEX_TAG \| JSON_HEX_AMP \| JSON_HEX_APOS \| JSON_HEX_QUOT)` |
| URL parameter | `rawurlencode` |
| Shell argument | `escapeshellarg` (and avoid shell calls) |
| Header | Strip CR/LF; use framework helpers |

### Deserialization

`unserialize()` on attacker-controlled input is RCE. Use `json_decode($data, associative: true, flags: JSON_THROW_ON_ERROR)`. If you must `unserialize`, pass `['allowed_classes' => [Foo::class]]`.

### File operations

```php
$path = realpath($baseDir . '/' . $userInput);
if ($path === false || !str_starts_with($path, realpath($baseDir))) {
    throw new SecurityException('Path traversal');
}
```

---

## php.ini Production Settings

| Setting | Value | Why |
|---------|-------|-----|
| `display_errors` | `Off` | Never leak stack traces |
| `log_errors` | `On` | Log to stderr (container) or file |
| `expose_php` | `Off` | Hide `X-Powered-By` |
| `session.cookie_secure` | `1` | HTTPS-only cookies |
| `session.cookie_httponly` | `1` | No JS access |
| `session.cookie_samesite` | `Lax` (or `Strict`) | CSRF defense |
| `session.use_strict_mode` | `1` | Reject uninitialized session IDs |
| `opcache.enable` | `1` | 3-10x throughput |
| `opcache.validate_timestamps` | `0` | In production only; rebuild on deploy |
| `opcache.preload` | path to preload script | Further 10-30% on Symfony/Laravel |
| `realpath_cache_size` | `4096K` | Reduces stat() syscalls |
| `memory_limit` | `256M` | Workers, not requests |
| `allow_url_include` | `0` | RFI prevention |

`opcache.preload` is non-trivial for Laravel because of facades; test before enabling.

---

## Performance Quick Wins

1. **OPcache + preload** -- biggest single win for any framework.
2. **PHP-FPM tuning** -- `pm = dynamic`, `pm.max_children = (RAM / per-worker-RSS)`. Static for low-variance workloads.
3. **Persistent connections** -- PDO `PDO::ATTR_PERSISTENT => true` only with PHP-FPM static workers and a connection-aware DB.
4. **Avoid N+1** -- batch with `WHERE id IN (...)` or framework eager-loading. Profile with Clockwork or Telescope.
5. **JIT** (`opcache.jit_buffer_size=128M`, `opcache.jit=tracing`) helps compute-heavy code, marginal on web requests.
6. **Cache the right thing** -- response cache > query cache > object cache. APCu for per-process, Redis for shared.

---

## Frameworks Reference

| Framework | When | Loki skill |
|-----------|------|-----------|
| Laravel | Most web apps; rich ecosystem | `skills/laravel.md` |
| Symfony | Long-lived enterprise; explicit DI | This module + Symfony docs |
| Slim / Mezzio | Microservices; PSR-15 middleware | This module |
| Vanilla PHP | Avoid for new projects > 1 file | This module |
| WordPress | CMS only; treat plugin code as legacy | `skills/healing.md` |

---

## Tooling Cheat Sheet

```bash
# Quality pipeline (run before commit)
composer install
vendor/bin/php-cs-fixer fix --dry-run --diff
vendor/bin/phpstan analyse --memory-limit=1G
vendor/bin/rector process --dry-run
vendor/bin/pest --coverage --min=80
composer audit

# Loki autonomous mode pre-commit
loki test --lang=php
```

---

## Integration with Other Skills

| Skill | Interaction |
|-------|-------------|
| `skills/laravel.md` | Always load alongside this module for Laravel projects |
| `skills/quality-gates.md` | Gate 2 invokes PHPStan; Gate 7 enforces coverage threshold |
| `skills/testing.md` | Pest/PHPUnit fall under the mandatory testing rules |
| `skills/healing.md` | Legacy PHP (5.x, 7.x) follows the healing pipeline; characterize before refactoring |
| `skills/production.md` | OPcache preload and PHP-FPM tuning belong in deployment runbooks |
| `references/php-laravel-patterns.md` | Deeper recipes (Doctrine vs Eloquent, queue patterns, deployment) |

---

## Quick Reference

```bash
# New PSR-4 package skeleton
composer init --name=acme/widget --type=library --require-dev="phpstan/phpstan:^2 pestphp/pest:^3"

# Add and pin a dependency for production
composer require vendor/package:^2.3 --update-with-dependencies

# Drop dev dependencies for shipping
composer install --no-dev --classmap-authoritative

# Burn down PHPStan from level N to N+1
vendor/bin/phpstan analyse --level=N+1 --generate-baseline phpstan-baseline.neon

# Apply Rector upgrade to PHP 8.3
vendor/bin/rector process src --set=PHP_83
```
