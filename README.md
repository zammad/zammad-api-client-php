# Zammad API Client for PHP (v3)

[![Tests](https://github.com/zammad/zammad-api-client-php/actions/workflows/tests.yml/badge.svg)](https://github.com/zammad/zammad-api-client-php/actions/workflows/tests.yml)
[![Latest Stable Version](https://poser.pugx.org/zammad/zammad-api-client-php/v)](https://packagist.org/packages/zammad/zammad-api-client-php)
[![Total Downloads](https://poser.pugx.org/zammad/zammad-api-client-php/downloads)](https://packagist.org/packages/zammad/zammad-api-client-php)

PSR-compliant PHP client for the [Zammad](https://zammad.com) REST API. PHP 8.1+.

**We want your feedback!**
[Report a bug](https://github.com/zammad/zammad-api-client-php/issues/new?template=v3-feedback.yml&labels=Zammad+API+Client+v3) ·
[Start a discussion](https://github.com/zammad/zammad-api-client-php/discussions)

The [features roadmap](https://github.com/zammad/zammad-api-client-ruby/blob/master/ROADMAP.md),
shared with the Ruby client and kept in its repository, shows what each client covers and
what users have asked for.

## Quick Start

**1. Install** via [Composer](https://getcomposer.org/) (published on [Packagist](https://packagist.org/packages/zammad/zammad-api-client-php)):

```bash
composer require zammad/zammad-api-client-php
```

Using Laravel or Symfony? See [Framework integration](#framework-integration) to
resolve `ZammadClient` from the container instead of constructing it by hand.

**2. Connect** — point the client at your Zammad instance and pass a
[personal access token](https://docs.zammad.org/en/latest/api/intro.html):

```php
require __DIR__ . '/vendor/autoload.php'; // skip if your framework autoloads

use ZammadAPIClient\Core\Auth;
use ZammadAPIClient\ZammadClient;

$client = ZammadClient::create('https://zammad.example', Auth::token('your-token'));
```

**3. Try it** — fetch, create, update and search tickets:

```php
use ZammadAPIClient\Endpoints\Tickets\TicketDTO;

// Fetch
$ticket = $client->ticket()->find(1);
echo $ticket->title; // typed property, IDE autocomplete

// Create (customer_id is required on creation; article is optional)
// For production code, resolve priority_id/state_id by name via
// TicketPriorityRepository / TicketStateRepository. See examples/cookbook/.
$created = $client->ticket()->create(new TicketDTO(
    title: 'Hello from v3',
    customer_id: 1,
    group_id: 1,
    priority_id: 2,
    state_id: 1,
    article: [
        'subject' => 'Hello',
        'body'    => 'Message body',
        'type'    => 'note',
    ],
));

// Partial update
$client->ticket()->patch($created->id, ['title' => 'Updated']);

// Search
foreach ($client->ticket()->search('error') as $ticket) {
    echo $ticket->title;
}
```

That's it. The rest of this README covers [authentication options](#authentication),
the [three interaction styles](#how-to-use), every [DTO](#data-transfer-objects-dtos)
and [error handling](#error-handling). Runnable recipes live in
[`examples/cookbook/`](examples/cookbook/README.md).

## How to use

This library offers three interaction styles. Choose based on your use case:

| Style | API | Best for |
|-------|-----|----------|
| **Repository + DTOs** (recommended) | `$client->ticket()->find()`, `create()`, `patch()`, `delete()` | Type-safe CRUD, IDE autocomplete, explicit intent. Use this by default. |
| **Stateful Resource** | `$client->ticket()->resource($id)->save()` / `destroy()` | Interactive editing — mutate properties step by step, only changes are sent. |
| **Raw HTTP** | `$client->getHandler()->get()`, `delete()`, etc. | Calling endpoints that have no dedicated repository. Escape hatch. |

Repositories are accessed via typed accessors: `$client->ticket()`, `$client->user()`, `$client->organization()`, `$client->group()`, `$client->role()`, `$client->ticketArticle()`, `$client->ticketState()`, `$client->ticketPriority()`, `$client->tag()`, `$client->textModule()`, `$client->link()`. The underlying `repo()` method is internal.

### Connecting

```php
use ZammadAPIClient\Core\Auth;
use ZammadAPIClient\ZammadClient;

// The URL is normalized — /api/v1 is appended automatically
$client = ZammadClient::create('https://zammad.example', Auth::token('your-token'));
```

### Fetching

```php
// Access via typed accessor — autocomplete, type-safe
$ticket = $client->ticket()->find(1);
$user   = $client->user()->find(1);
$group  = $client->group()->find(1);
```

### Accessing values

```php
$ticket = $client->ticket()->find(1);

echo $ticket->title;          // Typed property, IDE autocomplete
echo $ticket->state_id;       // ?int
echo $ticket->created_at;     // ?DateTimeImmutable

$data = $ticket->toArray();   // All values as array
$id   = $ticket->id;          // Server-assigned ID (null before create)
```

### Creating

```php
$ticket = $client->ticket()->create(new TicketDTO(
    title: 'My ticket',
    customer_id: 1,
    group_id: 1,
    priority_id: 2,
    state_id: 1,
    article: [
        'subject' => 'My ticket',
        'body'    => 'First message',
        'type'    => 'note',
    ],
));

echo $ticket->id; // Server-assigned after creation
```

### Updating

```php
$repo = $client->ticket();

// Send a DTO — only non-null fields are transmitted
$repo->patch(1, new TicketDTO(title: 'New title', group_id: 1));

// Partial update via array — only supplied fields change
$repo->patch(1, ['title' => 'New title', 'state_id' => 3]);

// Partial update via TicketUpdateDTO — only non-null fields sent
$repo->patch(1, new TicketUpdateDTO(title: 'New title'));
```

### Stateful resource

`$repo->resource($id)` returns a `Resource` wrapper — **not a DTO**. Properties are accessed and mutated via `__get`/`__set` magic (not typed properties), and changes are automatically tracked. `save()` sends only modified fields; `destroy()` sends DELETE.

```php
$repo = $client->ticket();

$r = $repo->resource(1);          // Returns Resource, fetches ticket #1
echo $r->title;                   // Reads current title
$r->title = 'Changed';            // Tracks old → new
$r->state_id = 3;                 // Tracks old → new
$r->save();                       // PUT {title, state_id} only
$r->destroy();                    // DELETE
```

Use this for interactive workflows where you read, modify, then write. For single-field changes, prefer `patch()`.

### Choosing the right update method

`patch()` is the only update method. It accepts arrays, `TicketUpdateDTO`, or any DTO (via `toArray()`). Zammad uses HTTP PUT for all updates and merges the payload with the existing resource. Null values are excluded from all request bodies, so absent fields are never overwritten.

| Signature | What it sends | Use case |
|-----------|---------------|----------|
| `patch($id, $array)` | Only the explicit array keys | Change one or two known fields. **Safest.** |
| `patch($id, $updateDto)` | Only the non-null DTO fields | IDE autocomplete on the mutable fields. |
| `patch($id, $dto)` | All non-null properties of the DTO (`toArray()`) | Replace multiple fields using a full DTO. |
| `resource($id)->save()` | Only actually changed fields (tracked) | Interactive editing with change tracking. |

```php
$repo = $client->ticket();

// Array — simplest for ad-hoc changes
$repo->patch(1, ['title' => 'New title', 'state_id' => 3]);

// TicketUpdateDTO — type-safe, IDE-friendly
$repo->patch(1, new TicketUpdateDTO(title: 'New title'));

// Full DTO — send a modified TicketDTO
$ticket = $repo->find(1);
$repo->patch(1, new TicketDTO(
    title: $ticket->title,
    group_id: 2, // changed from original
));

// Stateful resource — tracks property changes
$r = $repo->resource(1);
$r->title = 'Changed';
$r->state_id = 3;
$r->save(); // Sends only {title, state_id}
```

### Deleting

All repositories expose a `delete()` method. Repositories implementing `DeletableInterface` perform the actual API call. Other repositories throw a `BadMethodCallException` — catchable, unlike a fatal error.

| Repository | `delete()` | Notes |
|-----------|:----------:|-------|
| `TicketRepository` | ✓ | |
| `UserRepository` | ✓ | |
| `GroupRepository` | ✓ | |
| `OrganizationRepository` | ✓ | |
| `TextModuleRepository` | ✓ | |
| `TagRepository` | exception | Throws `BadMethodCallException`; use `add()` / `remove()` |
| `LinkRepository` | exception | Throws `BadMethodCallException`; use `add()` / `remove()` |
| `TicketArticleRepository` | exception | Zammad API does not allow article deletion |
| `TicketStateRepository` | exception | System resource, read-only |
| `TicketPriorityRepository` | exception | System resource, read-only |
| `RoleRepository` | exception | Zammad exposes no DELETE route for roles; patch `active` to `false` |

```php
$client->ticket()->delete(1);
$client->user()->delete(1);
```

### Searching

```php
$repo = $client->ticket();

// Full-text search — returns a lazy Generator (page by page)
// Use foreach directly; count()/array access requires iterator_to_array()
foreach ($repo->search('some text') as $ticket) {
    echo $ticket->title;
}

// Field-specific search
foreach ($repo->search('title:Error AND priority_id:1') as $ticket) {
    echo $ticket->number;
}

// PaginatedList — count(), totalCount(), page navigation
$list = $repo->searchList('error', ['per_page' => 25]);
echo $list->totalCount();
$list->page(2);
$list->each(function ($t) { echo $t->title; });
```

### Listing all

```php
$repo = $client->ticket();

// Lazy Generator — pages fetched on demand, memory-efficient
// Use in foreach; need count? Use list() for PaginatedList instead.
foreach ($repo->all() as $ticket) {
    echo $ticket->title;
}

// PaginatedList — count(), page navigation, each() callback
$list = $repo->list();
echo $list->count();                    // Items on current page
$list->page(2);                         // Jump to page 2
$list->pageNext();                      // Next page
$list->each(function ($t) { echo $t->title; });
```

### Ticket articles

```php
$repo = $client->ticketArticle();

// All articles for a ticket (paginated)
foreach ($repo->getForTicket(1) as $article) {
    echo $article->body;
}

// Download raw attachment content
$binary = $repo->getAttachmentContent(
    ticketId: 1, articleId: 5, attachmentId: 23,
);
```

### Tags

```php
$repo = $client->tag();

$repo->add('Ticket', $ticketId, 'urgent');
$repo->remove('Ticket', $ticketId, 'urgent');

foreach ($repo->all(['object' => 'Ticket', 'o_id' => $ticketId]) as $tag) {
    echo $tag->value;
}

$results = $repo->tagSearch('urg'); // Autocomplete
```

### Roles

Roles bundle permissions. A user carries them via `role_ids`, so the usual task is
resolving a role name to its numeric ID before creating or updating a user:

```php
$roles = [];
foreach ($client->role()->all() as $role) {
    $roles[$role->name] = $role->id; // 'Admin' => 1, 'Agent' => 2, 'Customer' => 3
}

$client->user()->create(new UserDTO(
    email: 'agent@example.com',
    firstname: 'New',
    lastname: 'Agent',
    role_ids: [$roles['Agent']],
));
```

Permissions and group access come along as IDs, and are writable on create and update:

```php
$client->role()->create(new RoleDTO(
    name: 'Supervisor',
    permission_ids: [10, 11],
    group_ids: [1 => 'full'],   // map of group ID to access level, agent roles only
));
```

`all()` and `find()` work with agent, admin and customer tokens. A customer however
only sees `id`, `active`, `permission_ids` and `group_ids` — Zammad replaces `name`
with the placeholder `Role_<id>` — so resolving a role by name needs an agent or admin
token. `search()`, `totalCount()`, `create()` and `patch()` require `admin.role` and
otherwise raise a `ForbiddenException`.

Zammad exposes no DELETE route for roles; deactivate one with
`$client->role()->patch($id, ['active' => false])` instead.

### CSV import

```php
$csv = file_get_contents('users.csv');
$result = $client->user()->import($csv);           // Returns import summary array
$result = $client->organization()->import($csv);   // Returns import summary array
$client->textModule()->import($csv);               // Returns import summary array
```

All `import()` methods return an `array` — the Zammad API response containing import statistics (rows processed, skipped, errors).
CSV format follows Zammad's import specification (header row with field names matching API field names).

## Examples

The primary example is the [`examples/cookbook/`](examples/cookbook/README.md) directory — runnable recipes covering tickets, stateful resources, pagination, error handling, impersonation, and search. Run them against any Zammad instance:

```bash
ZAMMAD_PHP_API_CLIENT_UNIT_TESTS_URL=https://your-zammad.example \
ZAMMAD_PHP_API_CLIENT_UNIT_TESTS_TOKEN=your-token \
php examples/cookbook/01-quick-start.php
```

> The env vars are named `...UNIT_TESTS...` for historical reasons. They are used by integration tests and the cookbook example. Unit tests (`make test`) need no env vars.

For user and organization CRUD examples, refer to the integration tests in [`test/Integration/`](test/Integration/) (`UserIntegrationTest.php`, `OrganizationIntegrationTest.php`). Side-by-side v2→v3 migration examples are in [`docs/migration-v3-examples.md`](docs/migration-v3-examples.md).

## Authentication

Credentials are a value of their own. `Auth` has a private constructor, so the
only way to build one is through the three named constructors below — an empty
token or username is rejected right there instead of surfacing as a 401 later.

```php
use ZammadAPIClient\Core\Auth;
use ZammadAPIClient\Core\ConnectionConfig;
use ZammadAPIClient\ZammadClient;

// Token — sends Authorization: Token token=your-token (Zammad personal access token)
$client = ZammadClient::create($url, Auth::token('your-token'));

// OAuth2 — sends Authorization: Bearer your-oauth-token (OAuth2 access token)
$client = ZammadClient::create($url, Auth::oauth2('your-oauth-token'));

// Basic Auth — sends Authorization: Basic base64(user:pass)
$client = ZammadClient::create($url, Auth::basic('admin@example.com', 'test'));

// Options
$client = ZammadClient::create($url, Auth::token('your-token'),
    new ConnectionConfig(verifySsl: false, maxRetries: 5),
);

// Pass a PSR-3 Logger to log HTTP requests and retries
$client = ZammadClient::create($url, Auth::token('your-token'),
    new ConnectionConfig(logger: $myLogger),
);
```

The client refuses to send a credential in cleartext: a `http://` URL pointing at
anything but the local machine throws an `InvalidArgumentException` instead of
leaking the token to the network. Loopback is exempt, so the local defaults keep
working. If the connection is protected by other means — a VPN, a service mesh, a
tunnel — opt out with `new ConnectionConfig(allowInsecureHttp: true)`.

The credential is applied per request by the transport layer, so it works the
same with any PSR-18 client. Guzzle is only the default — to use another one,
build the handler yourself:

```php
use ZammadAPIClient\Core\Transport\RequestHandler;

$handler = new RequestHandler($psr18Client, $psr17Factory, $url, auth: Auth::token('your-token'));
$client  = new ZammadClient($handler);
```

Runnable example: [`examples/cookbook/07-custom-http-client.php`](examples/cookbook/07-custom-http-client.php).
Container wiring and security notes: [Custom HTTP client](docs/custom-http-client.md).

| ConnectionConfig property | Type | Default | Description |
|---------------------------|------|---------|-------------|
| `maxRetries` | `int` | `3` | Number of retries on HTTP 429 before throwing `RateLimitException` |
| `verifySsl` | `bool` | `true` | Verify SSL certificate of the Zammad server |
| `timeout` | `int` | `30` | Total request timeout in seconds |
| `connectTimeout` | `int` | `10` | Connection timeout in seconds |
| `logger` | `?LoggerInterface` | `null` | PSR-3 Logger for HTTP request/retry logging |
| `allowInsecureHttp` | `bool` | `false` | Permit credentials over plain `http://` to a non-loopback host |

## Framework integration

Prefer to resolve `ZammadClient` from your framework's container instead of
constructing it by hand? Bridges are provided for Laravel and Symfony — configure
credentials once, then inject the same shared client everywhere.

Full runnable setups: [`examples/cookbook/08-laravel.php`](examples/cookbook/08-laravel.php)
and [`examples/cookbook/09-symfony.php`](examples/cookbook/09-symfony.php).

### Laravel

Supported: **Laravel 12 and 13**. Each of those is exercised in CI — see the
`bridge-laravel` job in [`.github/workflows/tests.yml`](.github/workflows/tests.yml).

The service provider is auto-discovered, so there is nothing to register. Publish
the config and set your credentials in `.env`:

```bash
php artisan vendor:publish --tag=zammad-config   # copies config to config/zammad.php
```

```env
ZAMMAD_URL=https://zammad.example
ZAMMAD_TOKEN=your-token
```

Then inject the shared `ZammadClient` anywhere via the container:

```php
use ZammadAPIClient\ZammadClient;

class TicketController
{
    public function __construct(private ZammadClient $zammad) {}

    public function show(int $id)
    {
        return $this->zammad->ticket()->find($id);
    }
}

// Or resolve manually: app(ZammadClient::class)
```

The packaged config is merged automatically, so `ZAMMAD_URL` and `ZAMMAD_TOKEN`
from `.env` work without publishing anything — and they keep working under
`php artisan config:cache`, because the environment is read while the config is
built rather than while the client is resolved.

A published `config/zammad.php` takes precedence over the environment. An empty
`url` there falls back to the built-in default; an empty `token` is an error —
resolving `ZammadClient` then throws
`InvalidArgumentException: API token must not be empty.` A value that is neither
unset nor a string is an error too, and the message names the key rather than a
file that may never have been published:
`InvalidArgumentException: config('zammad.url') must be a string, array given.`

Only if you opt this package out of package discovery: register
`ZammadAPIClient\Bridge\LaravelServiceProvider::class` yourself in
`bootstrap/providers.php`.

### Symfony

Supported: **Symfony 6.4 LTS, 7.x and 8.x**. Each of those is exercised in CI —
see the `bridge-symfony` and `install` jobs in [`.github/workflows/tests.yml`](.github/workflows/tests.yml).

#### With Symfony Flex

Every release ships a Flex recipe as release assets. Add it as a recipe source
once, **before** requiring the package, then require it as usual:

```bash
composer config --json extra.symfony.endpoint \
  '["https://github.com/zammad/zammad-api-client-php/releases/latest/download/index.json", "flex://defaults"]'
composer require zammad/zammad-api-client-php
```

The recipe registers the bundle, creates `config/packages/zammad.yaml` and adds
`ZAMMAD_URL` / `ZAMMAD_TOKEN` to `.env` — set the real values in `.env.local`.
`composer remove` takes all of it out again.

- Keep `flex://defaults` in the list, it is what serves Symfony's own recipes. If
  your `composer.json` already has an `extra.symfony.endpoint` list, add the URL
  to it instead of replacing it.
- Already installed the package? `composer recipes:install zammad/zammad-api-client-php --force`
  applies the recipe afterwards. `--force` overwrites an existing
  `config/packages/zammad.yaml`, so back up a hand-written one first.
- The recipe applies to 3.2.0 and later. The source lives in
  [`src/Bridge/Symfony/recipe/`](src/Bridge/Symfony/recipe).

#### Without Flex

Register the bundle in `config/bundles.php`:

```php
ZammadAPIClient\Bridge\SymfonyBundle::class => ['all' => true],
```

Configure credentials in `config/packages/zammad.yaml`:

```yaml
zammad:
    url: '%env(ZAMMAD_URL)%'
    token: '%env(ZAMMAD_TOKEN)%'
```

The file itself is not optional: Symfony calls a bundle's extension only for an
alias that has configuration, so without a `zammad:` section `ZammadClient` is
never registered and injecting it fails. The keys under it are optional, though
— a file containing nothing but `zammad: ~` is enough, and the bundle then reads
`ZAMMAD_URL` and `ZAMMAD_TOKEN` itself, falling back to `http://127.0.0.1:8098`
for the URL.

The client is registered as a lazy service, so the container compiles whether or
not credentials are present; a missing token surfaces the first time something
resolves `ZammadClient`. Which error you get depends on the form above. With the
`token` key omitted the bundle supplies an empty default, so you get
`InvalidArgumentException: API token must not be empty.` — with an explicit
`%env(ZAMMAD_TOKEN)%` Symfony itself raises
`EnvNotFoundException: Environment variable not found: "ZAMMAD_TOKEN".` before
the client is ever built.

Then type-hint `ZammadClient` in any service — autowiring injects the shared instance:

```php
use ZammadAPIClient\ZammadClient;

class TicketService
{
    public function __construct(private ZammadClient $zammad) {}

    public function findTicket(int $id)
    {
        return $this->zammad->ticket()->find($id);
    }
}
```

## Error Handling

All errors are typed exceptions:

```php
use ZammadAPIClient\Exceptions\{
    AuthenticationException,
    ForbiddenException,
    NotFoundException,
    ValidationException,
    RateLimitException,
    ServerErrorException,
    NetworkException,
};

try {
    $client->ticket()->find(999999);
} catch (NotFoundException $e) {
    echo $e->getMessage();          // "Resource not found: tickets/999999"
} catch (ValidationException $e) {
    print_r($e->errors);            // Per-field validation messages
} catch (AuthenticationException $e) {
    // Invalid credentials (401)
} catch (ForbiddenException $e) {
    // Valid credentials but insufficient permissions (403)
} catch (RateLimitException $e) {
    echo $e->retryAfterSeconds;     // Auto-retried, thrown on exhaustion (429)
} catch (ServerErrorException $e) {
    // Server error (5xx)
} catch (NetworkException $e) {
    // DNS, timeout, connection refused
}
```

| Exception | HTTP | Auto-retry | Properties |
|-----------|------|:----------:|------------|
| `AuthenticationException` | 401 | no | `$e->getMessage()` |
| `ForbiddenException` | 403 | no | `$e->getMessage()` |
| `NotFoundException` | 404 | no | `$e->getMessage()` |
| `ValidationException` | 422 | no | `$e->errors` (array, per-field) |
| `RateLimitException` | 429 | yes | `$e->retryAfterSeconds` |
| `ServerErrorException` | 5xx | no | `$e->getMessage()` |
| `NetworkException` | — | no | DNS, timeout, connection refused |

## Data Transfer Objects (DTOs)

Each repository returns typed DTOs. Below are the fields for each DTO. Fields marked **yes** have no default and are required in the constructor. Fields marked **creation** are nullable in the type signature but required by the Zammad API when creating a new resource — omitting them will result in a `ValidationException` (422).

The `id` field is available both as a property (`$dto->id`) and a convenience method (`$dto->id()`). Both return the same server-assigned ID; prefer the property for readability.

### TicketDTO

| Field | Type | Required | Notes |
|-------|------|:--------:|-------|
| `title` | `string` | yes | Subject line of the ticket |
| `group_id` | `?int` | — | Group responsible for the ticket |
| `priority_id` | `?int` | — | References TicketPriority; resolve by name via `TicketPriorityRepository` |
| `state_id` | `?int` | — | References TicketState; resolve by name via `TicketStateRepository` |
| `organization_id` | `?int` | — | Derived from customer's organization |
| `customer_id` | `?int` | **creation** | End-user who submitted the ticket (Zammad requires this on create) |
| `owner_id` | `?int` | — | Agent assigned to the ticket |
| `number` | `?string` | — | Human-readable ticket number (read-only) |
| `id` | `?int` | — | Server-assigned (null before creation) |
| `pending_time` | `?DateTimeImmutable` | — | ISO 8601 datetime for pending states |
| `article` | `?array` | — | Optional initial article. Array shape: `{ subject: string, body: string, type: string, internal?: bool, content_type?: string, ... }`. Use `TicketArticleType` enum constants (e.g. `TicketArticleType::Note->value`) for type-safe `type` values. |
| `created_at` | `?DateTimeImmutable` | — | Server-assigned (read-only) |
| `updated_at` | `?DateTimeImmutable` | — | Server-assigned (read-only) |
| `customFields` | `array` | — | Zammad custom fields (`string => mixed`). Named camelCase per Zammad API convention.

### TicketUpdateDTO

Used with `patch()` for partial ticket updates. Only non-null fields are sent to the API.

| Field | Type | Notes |
|-------|------|-------|
| `title` | `?string` | |
| `state_id` | `?int` | |
| `priority_id` | `?int` | |
| `group_id` | `?int` | |
| `owner_id` | `?int` | |
| `customer_id` | `?int` | |
| `note` | `?string` | Adds an internal note (article type 'note') on update |
| `pending_time` | `?DateTimeImmutable` | ISO 8601 datetime for pending states |

```php
// Example: reassign ticket and leave an internal note
$client->ticket()->patch(42, new TicketUpdateDTO(
    owner_id: 7,
    note: 'Reassigned from support queue.',
));
```

### UserDTO

| Field | Type | Required | Notes |
|-------|------|:--------:|-------|
| `login` | `?string` | — | Unique username |
| `email` | `?string` | — | Primary email address |
| `firstname` | `?string` | — | |
| `lastname` | `?string` | — | |
| `phone` | `?string` | — | |
| `organization_id` | `?int` | — | Primary organization |
| `organization_ids` | `?array` | — | Array of secondary organization IDs |
| `role_ids` | `?array` | — | Array of role IDs (e.g. `[2]` for Agent); resolve by name via `$client->role()` |
| `active` | `?bool` | — | Whether the user account is active |
| `id` | `?int` | — | Server-assigned |
| `created_at` | `?DateTimeImmutable` | — | Read-only |
| `updated_at` | `?DateTimeImmutable` | — | Read-only |
| `customFields` | `array` | — | |

### OrganizationDTO

| Field | Type | Required | Notes |
|-------|------|:--------:|-------|
| `name` | `string` | yes | Display name |
| `note` | `?string` | — | |
| `active` | `?bool` | — | |
| `id` | `?int` | — | Server-assigned |
| `created_at` | `?DateTimeImmutable` | — | Read-only |
| `updated_at` | `?DateTimeImmutable` | — | Read-only |
| `customFields` | `array` | — | |

### GroupDTO

| Field | Type | Required | Notes |
|-------|------|:--------:|-------|
| `name` | `string` | yes | Display name |
| `note` | `?string` | — | |
| `active` | `?bool` | — | |
| `id` | `?int` | — | Server-assigned |
| `created_at` | `?DateTimeImmutable` | — | Read-only |
| `updated_at` | `?DateTimeImmutable` | — | Read-only |
| `customFields` | `array` | — | |

### RoleDTO

| Field | Type | Required | Notes |
|-------|------|:--------:|-------|
| `name` | `string` | yes | Display label (e.g. `'Agent'`, `'Customer'`); masked as `Role_<id>` for customer tokens |
| `note` | `?string` | — | |
| `active` | `?bool` | — | |
| `default_at_signup` | `?bool` | — | Role assigned to users who sign up themselves |
| `permission_ids` | `?array` | — | IDs of the granted permissions; writable |
| `group_ids` | `?array` | — | Map of group ID to access level (`[1 => 'full']`); agent roles only, writable |
| `id` | `?int` | — | Server-assigned; used in `UserDTO::$role_ids` |
| `created_at` | `?DateTimeImmutable` | — | Read-only |
| `updated_at` | `?DateTimeImmutable` | — | Read-only |

### TicketArticleDTO

| Field | Type | Notes |
|-------|------|-------|
| `ticket_id` | `?int` | Parent ticket |
| `type` | `?string` | Channel type: `TicketArticleType::Note->value` (`'note'`), `Email` (`'email'`), `Phone` (`'phone'`), `Sms` (`'sms'`), `Web` (`'web'`) |
| `body` | `?string` | Message content |
| `content_type` | `?string` | MIME type: `'text/plain'` or `'text/html'` |
| `subject` | `?string` | Subject line for email-type articles |
| `from` | `?string` | Sender address/name |
| `to` | `?string` | Recipient address |
| `cc` | `?string` | CC address |
| `internal` | `?bool` | Whether it's an internal note (hidden from customer) |
| `in_reply_to` | `?string` | Message-ID for threading |
| `reply_to` | `?string` | Reply-To address |
| `message_id` | `?string` | Message-ID of this article |
| `origin_by_id` | `?int` | User who created the article (for impersonation) |
| `sender` | `?string` | Read-only: `'Customer'`, `'Agent'`, etc. |
| `type_id` | `?int` | Read-only |
| `sender_id` | `?int` | Read-only |
| `created_by_id` | `?int` | Read-only |
| `updated_by_id` | `?int` | Read-only |
| `created_by` | `?string` | Read-only |
| `updated_by` | `?string` | Read-only |
| `time_unit` | `?float` | Time accounting (minutes) |
| `attachments` | `?array` | Array of `{filename, data (base64), mime-type?}` |
| `id` | `?int` | Server-assigned |
| `created_at` | `?DateTimeImmutable` | Read-only |
| `updated_at` | `?DateTimeImmutable` | Read-only |

### TicketStateDTO

| Field | Type | Required | Notes |
|-------|------|:--------:|-------|
| `name` | `string` | yes | Display label (e.g. `'open'`, `'closed'`) |
| `state_type_id` | `?int` | — | Determines Zammad's automation behaviour |
| `note` | `?string` | — | |
| `active` | `?bool` | — | |
| `id` | `?int` | — | Server-assigned |
| `created_at` | `?DateTimeImmutable` | — | Read-only |
| `updated_at` | `?DateTimeImmutable` | — | Read-only |

### TicketPriorityDTO

| Field | Type | Required | Notes |
|-------|------|:--------:|-------|
| `name` | `string` | yes | Display label (e.g. `'2 normal'`, `'3 high'`) |
| `note` | `?string` | — | |
| `active` | `?bool` | — | |
| `id` | `?int` | — | Server-assigned |
| `created_at` | `?DateTimeImmutable` | — | Read-only |
| `updated_at` | `?DateTimeImmutable` | — | Read-only |

### TextModuleDTO

| Field | Type | Required | Notes |
|-------|------|:--------:|-------|
| `name` | `string` | yes | Display name |
| `keywords` | `?string` | — | Space-separated search keywords |
| `content` | `?string` | — | Template body with optional `#{...}` variables |
| `note` | `?string` | — | |
| `active` | `?bool` | — | |
| `id` | `?int` | — | Server-assigned |
| `created_at` | `?DateTimeImmutable` | — | Read-only |
| `updated_at` | `?DateTimeImmutable` | — | Read-only |

### TagDTO

| Field | Type | Notes |
|-------|------|-------|
| `id` | `?int` | Tag-assignment ID |
| `object` | `?string` | Object class name (e.g. `'Ticket'`) |
| `o_id` | `?int` | Numeric ID of the tagged object |
| `value` | `?string` | Tag string (e.g. `'urgent'`, `'bug'`) |

### LinkDTO

| Field | Type | Notes |
|-------|------|-------|
| `id` | `?int` | Server-assigned |
| `link_type_id` | `?int` | |
| `link_type` | `?string` | `'normal'`, `'parent'`, or `'child'` |
| `link_object_source` | `?string` | Source object type |
| `link_object_source_value` | `?int` | Source object ID |
| `link_object_target` | `?string` | Target object type |
| `link_object_target_value` | `?int` | Target object ID |
| `created_at` | `?DateTimeImmutable` | Read-only |
| `updated_at` | `?DateTimeImmutable` | Read-only |

## Impersonation

Impersonation is scoped to its own client instance — wrap the handler in an
`ImpersonationHandler`. It decorates the handler you hand it, so the credentials
of the original client carry over; the only thing it adds is the `From` header.
That original client keeps acting as the authenticated user, so there is no state
to reset and nothing can leak between calls.

```php
use ZammadAPIClient\Core\Auth;
use ZammadAPIClient\Core\Transport\ImpersonationHandler;
use ZammadAPIClient\ZammadClient;

$client = ZammadClient::create('https://zammad.example', Auth::token('your-token'));

// Accepts user ID (int), login, or email (string); no credentials needed here —
// they come from $client's handler
$asUser = new ZammadClient(new ImpersonationHandler($client->getHandler(), 1));
$ticket = $asUser->ticket()->find(42);

$asAgent = new ZammadClient(new ImpersonationHandler($client->getHandler(), 'agent@example.com'));

// $client itself is unaffected
```

A runnable recipe is in [`examples/cookbook/05-impersonation.php`](examples/cookbook/05-impersonation.php).

## Development

```bash
composer install
make test             # Unit tests (<1s, no Docker, no Zammad needed)
make test-integration # Integration tests (requires a running Zammad instance)
```

### Unit tests

No environment variables needed. Unit tests mock the HTTP layer and run fully isolated.

### Framework bridge tests

The Laravel and Symfony bridges are tested from **separate Composer projects** under
[`test/Bridge/`](test/Bridge), each with its own `vendor/`:

```bash
make bridge-install   # one-time: installs both bridge projects
make test-bridge      # PHPStan (level max) + PHPUnit for both bridges
```

`make test` runs them too, and skips them with a hint when they are not installed.

They are separate projects on purpose. Resolved together, the two frameworks
deadlock: every Laravel release that tolerates PHPUnit 11 requires
`symfony/http-kernel ^7` or newer, so a single lock file could never cover
Symfony 6.4. Separate projects also keep the frameworks out of the root
`require-dev`, so `composer install` for day-to-day work stays small.

No Zammad instance and no HTTP traffic are involved — these exercise container
wiring only.

### Install tests

The bridge tests above build test projects of their own, so they cannot see a
conflict between the client's dependencies and what a real application locks.
[`test/Install/run.sh`](test/Install/run.sh) closes that gap: it creates a fresh
`laravel/laravel` or `symfony/skeleton`, runs a plain `composer require` against
this checkout and checks that `ZammadClient` resolves from the container:

```bash
make test-install                          # latest Laravel and Symfony
test/Install/run.sh symfony "6.4.*"        # one framework, one skeleton version
```

Needs PHP, Composer and network access. CI runs it for Laravel 12/13 and
Symfony 6.4/7.4/8.x in the `install` job.

### Integration tests

These require a running Zammad instance and authentication credentials:

| Variable | Required | Default | Description |
|---|---|---|---|
| `ZAMMAD_PHP_API_CLIENT_UNIT_TESTS_URL` | Yes | `http://localhost:3000` | Zammad server URL (without /api/v1) |
| `ZAMMAD_PHP_API_CLIENT_UNIT_TESTS_TOKEN` | No | — | Token authentication (preferred) |
| `ZAMMAD_PHP_API_CLIENT_UNIT_TESTS_USERNAME` | No* | — | Username for basic auth |
| `ZAMMAD_PHP_API_CLIENT_UNIT_TESTS_PASSWORD` | No* | — | Password for basic auth |

\* Either `ZAMMAD_PHP_API_CLIENT_UNIT_TESTS_TOKEN` or `USERNAME`+`PASSWORD` must be set.

The credentials need admin permissions: some suites touch admin-only endpoints
(e.g. `RoleIntegrationTest` calls `totalCount()`, which goes through `/api/v1/roles/search`).

## Migration from v2

See [docs/migration-v3-examples.md](docs/migration-v3-examples.md) for side-by-side code examples.
v2 reference documentation is preserved in [docs/v2-reference.md](docs/v2-reference.md).

| v2 | v3 |
|----|----|
| `new Client(['url' => ..., 'http_token' => ...])` | `ZammadClient::create($url, Auth::token(...))` |
| `$client->resource(TICKET)->get(1)` | `$client->ticket()->find(1)` |
| `$ticket->getValue('title')` | `$ticket->title` |
| `$ticket->getValues()` | `$ticket->toArray()` |
| `$ticket->setValue('title', 'x'); $ticket->save()` | `$client->ticket()->patch(1, ['title' => 'x'])` |
| `if ($ticket->hasError()) { $ticket->getError(); }` | `catch (NotFoundException $e) { $e->getMessage(); }` |
| `$client->resource(TICKET)->search('term')` | `$client->ticket()->search('term')` |
| `$client->resource(TICKET)->all()` | `$client->ticket()->all()` |
| `$ticket->delete()` | `$client->ticket()->delete($id)` |
| `$client->resource(TAG)->add($ticketId, 'tag', 'Ticket')` | `$client->tag()->add('Ticket', $ticketId, 'tag')` *(order changed)* |

## License

AGPL-3.0 or MIT.
