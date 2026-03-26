
This provider MUST be used to supply listeners for DeferredCallbackFailed events.

It SHALL provide a LogDeferredCallbackFailure listener for each such event.
The logger MAY be customized via setLogger().

***

* Full name: `\FastForward\Defer\EventDispatcher\ListenerProvider\DeferredCallbackListenerProvider`
* This class is marked as **final** and can't be subclassed
* This class implements:
  `ListenerProviderInterface`,
  `LoggerAwareInterface`
* This class is a **Final class**

## Methods

### __construct

Constructs a new DeferredCallbackListenerProvider instance.

```php
public __construct(\Psr\Log\LoggerInterface|null $logger = new \Psr\Log\NullLogger()): mixed
```

**Parameters:**

| Parameter | Type                               | Description                                |
|-----------|------------------------------------|--------------------------------------------|
| `$logger` | **\Psr\Log\LoggerInterface\|null** | the logger to use for listeners (optional) |

***

### setLogger

Sets the logger to be used by listeners.

```php
public setLogger(\Psr\Log\LoggerInterface $logger): void
```

**Parameters:**

| Parameter | Type                         | Description       |
|-----------|------------------------------|-------------------|
| `$logger` | **\Psr\Log\LoggerInterface** | the logger to set |

***

### getListenersForEvent

Returns listeners for the given event.

```php
public getListenersForEvent(object $event): iterable
```

This method MUST yield a LogDeferredCallbackFailure listener for DeferredCallbackFailed events.

**Parameters:**

| Parameter | Type       | Description                    |
|-----------|------------|--------------------------------|
| `$event`  | **object** | the event to get listeners for |

**Return Value:**

the listeners for the event

***
