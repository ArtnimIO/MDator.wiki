# Notifications

## Overview

Notifications are the fan-out dispatch mechanism in MDator. Unlike [requests](Requests-and-Handlers), which route to exactly one handler, a notification is broadcast to **zero or more handlers**. This makes them ideal for domain events, side effects, and cross-cutting reactions where multiple subsystems need to respond to the same event.

## Defining Notifications

Mark your notification type with the `INotification` marker interface:

```csharp
public interface INotification;
```

**Example:**

```csharp
using MDator;

public record OrderPlaced(int OrderId) : INotification;

public record UserRegistered(int UserId, string Email) : INotification;
```

Notifications are typically modeled as immutable records representing something that has already happened.

## Notification Handlers

Implement `INotificationHandler<TNotification>` for each handler that should react to a notification type. Multiple handlers can exist for the same notification.

**Interface signature:**

```csharp
public interface INotificationHandler<in TNotification>
    where TNotification : INotification
{
    Task Handle(TNotification notification, CancellationToken cancellationToken);
}
```

**Example -- two handlers for the same notification:**

```csharp
using MDator;

public record OrderPlaced(int OrderId) : INotification;

public sealed class SendOrderConfirmationEmail : INotificationHandler<OrderPlaced>
{
    public Task Handle(OrderPlaced notification, CancellationToken cancellationToken)
    {
        Console.WriteLine($"Sending confirmation email for order {notification.OrderId}");
        return Task.CompletedTask;
    }
}

public sealed class UpdateInventory : INotificationHandler<OrderPlaced>
{
    public Task Handle(OrderPlaced notification, CancellationToken cancellationToken)
    {
        Console.WriteLine($"Updating inventory for order {notification.OrderId}");
        return Task.CompletedTask;
    }
}
```

Both handlers will be invoked when `OrderPlaced` is published.

## Publishing

Use `IPublisher.Publish` (or `IMediator.Publish`, since `IMediator` extends `IPublisher`) to broadcast a notification:

```csharp
await mediator.Publish(new OrderPlaced(7));
```

**Interface signatures:**

```csharp
public interface IPublisher
{
    Task Publish<TNotification>(TNotification notification, CancellationToken cancellationToken = default)
        where TNotification : INotification;

    Task Publish(object notification, CancellationToken cancellationToken = default);
}
```

Both a generic overload (compile-time type known) and an object overload (runtime type dispatch) are available. The generic overload routes directly to a generated `PublishCore_*` method via a compile-time switch, just like request dispatch.

**Publishing from inside a command handler (domain event pattern):**

```csharp
public sealed class PlaceOrderHandler : IRequestHandler<PlaceOrder, OrderConfirmation>
{
    private readonly IPublisher _publisher;
    private readonly IOrderRepository _orders;

    public PlaceOrderHandler(IPublisher publisher, IOrderRepository orders)
    {
        _publisher = publisher;
        _orders = orders;
    }

    public async Task<OrderConfirmation> Handle(PlaceOrder request, CancellationToken cancellationToken)
    {
        var order = await _orders.Create(request, cancellationToken);

        // Raise domain event -- fans out to all OrderPlaced handlers
        await _publisher.Publish(new OrderPlaced(order.Id), cancellationToken);

        return new OrderConfirmation(order.Id);
    }
}
```

## Publisher Strategies

The publisher strategy determines how multiple handlers for the same notification are invoked. MDator ships three built-in strategies:

| Strategy | Behavior | Error Handling |
|---|---|---|
| `ForEachAwaitPublisher` | Sequential -- handlers run one at a time, awaited in order | First exception propagates immediately; remaining handlers do not run |
| `TaskWhenAllPublisher` | Parallel -- all handlers started concurrently via `Task.WhenAll` | All exceptions aggregated |
| `TaskWhenAllContinuationPublisher` | Parallel via `Task.Run` -- each handler runs on the thread pool | All exceptions aggregated |

`ForEachAwaitPublisher` is the default (matching MediatR's behavior).

**Configuring a different publisher:**

```csharp
services.AddMDator(cfg =>
{
    // Parallel execution, aggregate all errors:
    cfg.NotificationPublisher = new TaskWhenAllPublisher();
});
```

For more detail on each strategy and guidance on choosing between them, see [Notification Publishers](Notification-Publishers).

## What If There Is No Handler?

`Publish` completes silently when no `INotificationHandler<T>` is registered for the notification type -- this matches MediatR's behaviour and applies whether the dispatch happens via the compile-time switch or the runtime fallback. The publisher strategy still runs over an empty handler list and returns `Task.CompletedTask`.

For notification types not in the compile-time switch (for example, types loaded from a plugin assembly that did not run the source generator), dispatch goes through `RuntimeDispatch.PublishFallback`, which resolves handlers from DI for the runtime notification type. Earlier MDator releases short-circuited the default arm to `Task.CompletedTask`, silently dropping the message even when handlers were registered; that gap was closed in v0.3.

## How It Works Internally

When you call `mediator.Publish(new OrderPlaced(7))`, the generated code:

1. **Routes via a type switch** -- The generic `Publish<T>` method switches on the notification type and calls the generated `PublishCore_OrderPlaced` method.

2. **Resolves all handlers from DI** -- The `PublishCore_*` method calls `sp.GetServices<INotificationHandler<OrderPlaced>>()` to get all registered handlers for that notification type.

3. **Wraps handlers into executors** -- Each handler is wrapped in a `NotificationHandlerExecutor` struct:

    ```csharp
    public readonly struct NotificationHandlerExecutor(
        object handlerInstance,
        Func<INotification, CancellationToken, Task> callback)
    {
        public object HandlerInstance { get; }
        public Func<INotification, CancellationToken, Task> HandlerCallback { get; }
    }
    ```

    The `HandlerInstance` is exposed so publisher strategies can perform identity-based deduplication if needed. The `HandlerCallback` is a closed-over delegate that calls the handler's `Handle` method.

4. **Delegates to the publisher strategy** -- The list of executors, the notification, and the cancellation token are passed to the configured `INotificationPublisher`, which decides how to invoke them (sequentially, in parallel, etc.).

## Handler Ordering

The order in which notification handlers execute depends on two factors:

1. **Registration order** -- Handlers are registered in the order the source generator discovers them. Discovery order follows source file processing order within the compilation, which is generally deterministic for a given project but not explicitly guaranteed across builds.

2. **Publisher strategy** -- With `ForEachAwaitPublisher` (the default), handlers execute sequentially in registration order. With `TaskWhenAllPublisher` or `TaskWhenAllContinuationPublisher`, handlers execute concurrently, so ordering is not meaningful.

If you need strict ordering guarantees, consider using `ForEachAwaitPublisher` and controlling registration order via explicit DI registration rather than relying on discovery order.

---
**Previous:** [Requests and Handlers](Requests-and-Handlers) | **Next:** [Pipeline Behaviors](Pipeline-Behaviors)
