
Creates a new Defer instance, optionally registering a callback immediately.

This function MUST return a DeferInterface implementation. If a callback is provided, it SHALL be registered.

***

* Full name: `defer`
* Defined in: `src/functions.php`

## Parameters

| Parameter    | Type               | Description                         |
|--------------|--------------------|-------------------------------------|
| `$callback`  | **callable\|null** | the callback to register (optional) |
| `$arguments` | **mixed**          | Arguments for the callback.         |

## Return Value

**\FastForward\Defer\DeferInterface**

the Defer instance
