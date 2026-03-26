
Event representing a failed deferred callback execution.

This event MUST be dispatched whenever a deferred callback throws an exception.
It SHALL encapsulate the throwable, the callback description, and the callback arguments.
Consumers of this event MUST NOT modify its properties.

***

* Full name: `\FastForward\Defer\EventDispatcher\Event\DeferredCallbackFailed`

## Properties

### throwable

```php
public \Throwable $throwable
```

***

### callback

```php
public ?string $callback
```

***

### arguments

```php
public array $arguments
```

***

## Methods

### __construct

Constructs a new DeferredCallbackFailed event.

```php
public __construct(\Throwable $throwable, string|null $callback = null, array $arguments = []): mixed
```

**Parameters:**

| Parameter    | Type             | Description                                   |
|--------------|------------------|-----------------------------------------------|
| `$throwable` | **\Throwable**   | the exception thrown by the callback          |
| `$callback`  | **string\|null** | the description of the callback, if available |
| `$arguments` | **array**        | the arguments passed to the callback          |

***
