
This is an automatically generated documentation for **Fast Forward Deferred Callbacks utility classes**.

## Namespaces

### \FastForward\Defer

#### Classes

| Class                                        | Description                                                                                        |
|----------------------------------------------|----------------------------------------------------------------------------------------------------|
| [`Defer`](./classes/FastForward/Defer/Defer) | This class MUST be used to manage deferred callbacks that SHALL be executed at the end of a scope. |

#### Interfaces

| Interface                                                                      | Description                                                                                      |
|--------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| [`DeferInterface`](./classes/FastForward/Defer/DeferInterface)                 | This interface MUST be implemented by any class that manages deferred callbacks.                 |
| [`ErrorReporterInterface`](./classes/FastForward/Defer/ErrorReporterInterface) | This interface MUST be implemented by any class that reports exceptions from deferred callbacks. |

#### Functions

| Function                       | Description                                                                                             |
|--------------------------------|---------------------------------------------------------------------------------------------------------|
| [`defer()`](./functions/defer) | Creates a new Defer instance, optionally registering a callback immediately.                            |
| [`using()`](./functions/using) | Executes a callback within a controlled scope, ensuring resources are released at the end.              |
| [`scope()`](./functions/scope) | Executes a callback within a deferred scope, ensuring all registered callbacks are executed at the end. |

### \FastForward\Defer\ErrorReporter

#### Classes

| Class                                                                                                          | Description                                                                                                                    |
|----------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------|
| [`CompositeErrorReporter`](./classes/FastForward/Defer/ErrorReporter/CompositeErrorReporter)                   | Aggregates multiple error reporters and delegates error reporting to all of them.                                              |
| [`ErrorLogErrorReporter`](./classes/FastForward/Defer/ErrorReporter/ErrorLogErrorReporter)                     | This error reporter implementation MUST log all reported exceptions using error_log.                                           |
| [`NullErrorReporter`](./classes/FastForward/Defer/ErrorReporter/NullErrorReporter)                             | This error reporter implementation MUST ignore all reported exceptions.                                                        |
| [`PsrEventDispatcherErrorReporter`](./classes/FastForward/Defer/ErrorReporter/PsrEventDispatcherErrorReporter) | This error reporter implementation MUST dispatch all reported exceptions as events using a PSR-14 compatible event dispatcher. |
| [`PsrLoggerErrorReporter`](./classes/FastForward/Defer/ErrorReporter/PsrLoggerErrorReporter)                   | This error reporter implementation MUST log all reported exceptions using a PSR-3 compatible logger.                           |

### \FastForward\Defer\EventDispatcher\Event

#### Classes

| Class                                                                                                | Description                                              |
|------------------------------------------------------------------------------------------------------|----------------------------------------------------------|
| [`DeferredCallbackFailed`](./classes/FastForward/Defer/EventDispatcher/Event/DeferredCallbackFailed) | Event representing a failed deferred callback execution. |

### \FastForward\Defer\EventDispatcher\Listener

#### Classes

| Class                                                                                                           | Description                                                                             |
|-----------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------|
| [`LogDeferredCallbackFailure`](./classes/FastForward/Defer/EventDispatcher/Listener/LogDeferredCallbackFailure) | Listener that logs failed deferred callback executions using a PSR-3 compatible logger. |

### \FastForward\Defer\EventDispatcher\ListenerProvider

#### Classes

| Class                                                                                                                               | Description                                                                       |
|-------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------|
| [`DeferredCallbackListenerProvider`](./classes/FastForward/Defer/EventDispatcher/ListenerProvider/DeferredCallbackListenerProvider) | This provider MUST be used to supply listeners for DeferredCallbackFailed events. |

### \FastForward\Defer\Middleware

#### Classes

| Class                                                                       | Description                                                                                   |
|-----------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|
| [`DeferMiddleware`](./classes/FastForward/Defer/Middleware/DeferMiddleware) | This middleware MUST be used to inject and manage a Defer instance in a PSR-15 ServerRequest. |

### \FastForward\Defer\Support

#### Classes

| Class                                                                        | Description                                                                                   |
|------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|
| [`CallbackDescriber`](./classes/FastForward/Defer/Support/CallbackDescriber) | This utility class MUST be used to generate human-readable descriptions for any PHP callable. |
