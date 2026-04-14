# Notification Publishers

## Overview

When you call `mediator.Publish(notification)`, MDator fans out to every registered `INotificationHandler<T>`. The `INotificationPublisher` interface controls *how* those handlers are scheduled -- sequentially, in parallel, or with custom logic.

MDator ships three built-in publishers. You can also implement your own.

```csharp
public interface INotificationPublisher
{
    Task Publish(
        IReadOnlyList<NotificationHandlerExecutor> handlerExecutors,
        INotification notification,
        CancellationToken cancellationToken);
}
```

The publisher receives a list of `NotificationHandlerExecutor` structs, each representing a handler ready to invoke. The publisher decides the scheduling strategy.

**Source:** `src/MDator.Abstractions/INotificationPublisher.cs`

## ForEachAwaitPublisher (Default)

Invokes handlers **sequentially**, awaiting each one before starting the next. The first exception propagates immediately and remaining handlers do not run.

```csharp
services.AddMDator(cfg =>
{
    cfg.NotificationPublisher = new ForEachAwaitPublisher();
});
```

This matches MediatR's default behavior. The implementation is straightforward:

```csharp
for (var i = 0; i < handlerExecutors.Count; i++)
{
    await handlerExecutors[i].HandlerCallback(notification, cancellationToken)
        .ConfigureAwait(false);
}
```

**When to use:** When handler execution order matters, when you want fail-fast behavior, or when handlers have side effects that must not run concurrently.

**Source:** `src/MDator/ForEachAwaitPublisher.cs`

## TaskWhenAllPublisher

Starts all handler tasks concurrently, then awaits them with `Task.WhenAll`. All handlers run to completion (or failure). If multiple handlers throw, their exceptions are aggregated into an `AggregateException`.

```csharp
services.AddMDator(cfg =>
{
    cfg.NotificationPublisher = new TaskWhenAllPublisher();
});
```

The implementation collects tasks into an array and awaits them together:

```csharp
var tasks = new Task[handlerExecutors.Count];
for (var i = 0; i < handlerExecutors.Count; i++)
{
    tasks[i] = handlerExecutors[i].HandlerCallback(notification, cancellationToken);
}
return Task.WhenAll(tasks);
```

Each handler's task begins executing when `HandlerCallback` is called. If the handler method is synchronous up to its first `await`, the synchronous portion runs inline on the calling thread before the loop moves to the next handler.

**When to use:** When handlers are independent and you want maximum throughput while still collecting all errors.

**Source:** `src/MDator/TaskWhenAllPublisher.cs`

## TaskWhenAllContinuationPublisher

Wraps each handler invocation in `Task.Run`, offloading execution to the thread pool immediately, then awaits all tasks with `Task.WhenAll`. This differs from `TaskWhenAllPublisher` in that even the synchronous preamble of each handler runs on a separate thread pool thread.

```csharp
services.AddMDator(cfg =>
{
    cfg.NotificationPublisher = new TaskWhenAllContinuationPublisher();
});
```

The implementation:

```csharp
var tasks = new Task[handlerExecutors.Count];
for (var i = 0; i < handlerExecutors.Count; i++)
{
    tasks[i] = Task.Run(
        () => handlerExecutors[i].HandlerCallback(notification, cancellationToken),
        cancellationToken);
}
return Task.WhenAll(tasks);
```

**When to use:** When handlers have CPU-bound preambles (validation, serialization) that would otherwise block the caller's thread. The `Task.Run` ensures no handler monopolizes the calling thread before its first `await`.

**Source:** `src/MDator/TaskWhenAllContinuationPublisher.cs`

## The NotificationHandlerExecutor Struct

Each handler is wrapped in a `NotificationHandlerExecutor` before being passed to the publisher:

```csharp
public readonly struct NotificationHandlerExecutor(
    object handlerInstance,
    Func<INotification, CancellationToken, Task> callback)
{
    public object HandlerInstance { get; }
    public Func<INotification, CancellationToken, Task> HandlerCallback { get; }
}
```

- **HandlerInstance** -- The resolved handler object. Exposed so publishers can perform identity-based deduplication when the same handler is subscribed to multiple base notification types.
- **HandlerCallback** -- A delegate that casts the `INotification` to the correct concrete type and calls the handler's `Handle` method.

The generated `PublishCore_*` method builds this list by resolving all `INotificationHandler<T>` instances from the service provider, then constructing an executor for each:

```csharp
var __all = _sp.GetServices<INotificationHandler<OrderPlaced>>();
var __list = new List<NotificationHandlerExecutor>();
foreach (var __h in __all)
{
    var __hCapture = __h;
    __list.Add(new NotificationHandlerExecutor(
        __hCapture,
        (__msg, __ct) => __hCapture.Handle((OrderPlaced)__msg, __ct)));
}
return _publisher.Publish(__list, notification, ct);
```

**Source:** `src/MDator.Abstractions/INotificationPublisher.cs`

## Custom Publishers

To implement a custom notification publisher, implement `INotificationPublisher` and assign it to `cfg.NotificationPublisher`.

### Example: Fire-and-Forget Publisher

A publisher that starts all handlers but does not await them. Useful for background processing where you accept the risk of unobserved exceptions:

```csharp
public sealed class FireAndForgetPublisher : INotificationPublisher
{
    public Task Publish(
        IReadOnlyList<NotificationHandlerExecutor> handlerExecutors,
        INotification notification,
        CancellationToken cancellationToken)
    {
        for (var i = 0; i < handlerExecutors.Count; i++)
        {
            // Fire and forget -- caller returns immediately.
            // Consider logging unobserved exceptions via
            // TaskScheduler.UnobservedTaskException in production.
            _ = handlerExecutors[i].HandlerCallback(notification, cancellationToken);
        }
        return Task.CompletedTask;
    }
}
```

Register it:

```csharp
services.AddMDator(cfg =>
{
    cfg.NotificationPublisher = new FireAndForgetPublisher();
});
```

### Example: Rate-Limited Publisher

A publisher that limits concurrency using `SemaphoreSlim`:

```csharp
public sealed class RateLimitedPublisher(int maxConcurrency) : INotificationPublisher
{
    private readonly SemaphoreSlim _semaphore = new(maxConcurrency);

    public async Task Publish(
        IReadOnlyList<NotificationHandlerExecutor> handlerExecutors,
        INotification notification,
        CancellationToken cancellationToken)
    {
        var tasks = new Task[handlerExecutors.Count];
        for (var i = 0; i < handlerExecutors.Count; i++)
        {
            var executor = handlerExecutors[i];
            tasks[i] = Task.Run(async () =>
            {
                await _semaphore.WaitAsync(cancellationToken);
                try
                {
                    await executor.HandlerCallback(notification, cancellationToken);
                }
                finally
                {
                    _semaphore.Release();
                }
            }, cancellationToken);
        }
        await Task.WhenAll(tasks);
    }
}
```

## Choosing a Strategy

| Strategy | Execution | Error behavior | Best for |
|---|---|---|---|
| `ForEachAwaitPublisher` | Sequential, one at a time | First exception stops execution | Order-dependent handlers, fail-fast scenarios, side-effect-heavy handlers |
| `TaskWhenAllPublisher` | Concurrent, synchronous preamble inline | All errors aggregated into `AggregateException` | Independent I/O-bound handlers, wanting all errors at once |
| `TaskWhenAllContinuationPublisher` | Concurrent via `Task.Run` from the start | All errors aggregated into `AggregateException` | Handlers with CPU-bound preambles, maximum parallelism |
| Custom | You decide | You decide | Rate limiting, fire-and-forget, logging, metrics |

In most applications, the default `ForEachAwaitPublisher` is the right choice. Switch to a parallel publisher only when you have measured a bottleneck in notification dispatch and your handlers are safe to run concurrently.

---
**Previous:** [Configuration Reference](Configuration-Reference) | **Next:** [MediatR Migration Guide](MediatR-Migration-Guide)
