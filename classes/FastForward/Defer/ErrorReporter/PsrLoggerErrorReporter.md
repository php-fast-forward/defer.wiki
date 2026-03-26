
This error reporter implementation MUST log all reported exceptions using a PSR-3 compatible logger.

It SHALL provide a detailed log message including the exception class, message, file, line, callback description, and arguments.
This class MUST NOT throw exceptions during reporting.

***

* Full name: `\FastForward\Defer\ErrorReporter\PsrLoggerErrorReporter`
* This class is marked as **final** and can't be subclassed
* This class implements:
  [`\FastForward\Defer\ErrorReporterInterface`](../ErrorReporterInterface)
* This class is a **Final class**

## Methods

### __construct

Constructs a new PsrLoggerErrorReporter instance.

```php
public __construct(\Psr\Log\LoggerInterface $logger): mixed
```

**Parameters:**

| Parameter | Type                         | Description                                 |
|-----------|------------------------------|---------------------------------------------|
| `$logger` | **\Psr\Log\LoggerInterface** | the PSR-3 logger to use for error reporting |

***

### report

Reports a throwable using the PSR-3 logger.

```php
public report(\Throwable $throwable, callable|null $callback = null, array $args = []): void
```

This method MUST log the exception details and callback description. It MUST NOT throw exceptions.

**Parameters:**

| Parameter    | Type               | Description                              |
|--------------|--------------------|------------------------------------------|
| `$throwable` | **\Throwable**     | the exception or error to report         |
| `$callback`  | **callable\|null** | the related callback, if available       |
| `$args`      | **array**          | arguments passed to the callback, if any |

***
