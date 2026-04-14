# Exception Handling

## Overview

MDator provides two exception interception mechanisms:

- **Exception handlers** (`IRequestExceptionHandler`) -- can recover from an exception by converting it into a response, effectively swallowing the exception.
- **Exception actions** (`IRequestExceptionAction`) -- observe exceptions for side effects (logging, metrics, alerting) but cannot recover from them.

Both are type-specific: you declare which request type and which exception type each handler or action targets. The source generator orders them by exception type specificity at compile time, ensuring that the most-derived exception handler runs first.

## IRequestExceptionHandler&lt;TRequest, TResponse, TException&gt;

An exception handler can intercept an exception and convert it into a synthesized response, preventing the exception from propagating to the caller.

```csharp
public interface IRequestExceptionHandler<in TRequest, TResponse, in TException>
    where TRequest : notnull
    where TException : Exception
{
    Task Handle(
        TRequest request,
        TException exception,
        RequestExceptionHandlerState<TResponse> state,
        CancellationToken cancellationToken);
}
```

The handler receives the original request, the caught exception, a mutable `state` object, and a cancellation token. To recover from the exception, call `state.SetHandled(response)` with a fallback response value.

### Example: Recovery Handler

```csharp
using MDator;

public record GetProduct(Guid Id) : IRequest<GetProductResult>;
public record GetProductResult(Product? Product, string? Error);

public sealed class ProductNotFoundExceptionHandler
    : IRequestExceptionHandler<GetProduct, GetProductResult, ProductNotFoundException>
{
    public Task Handle(
        GetProduct request,
        ProductNotFoundException exception,
        RequestExceptionHandlerState<GetProductResult> state,
        CancellationToken ct)
    {
        // Convert the exception into a graceful error response
        state.SetHandled(new GetProductResult(null, exception.Message));
        return Task.CompletedTask;
    }
}
```

When `ProductNotFoundException` is thrown during `GetProduct` handling, this handler intercepts it and returns a result with an error message instead of letting the exception propagate.

### RequestExceptionHandlerState&lt;TResponse&gt;

The `RequestExceptionHandlerState<TResponse>` class is the mechanism through which a handler signals recovery:

```csharp
public sealed class RequestExceptionHandlerState<TResponse>
{
    public bool Handled { get; private set; }
    public TResponse? Response { get; private set; }

    public void SetHandled(TResponse response)
    {
        Handled = true;
        Response = response;
    }
}
```

- **`Handled`** -- `false` by default. Set to `true` when `SetHandled` is called.
- **`Response`** -- The synthesized response. Only meaningful when `Handled` is `true`.
- **`SetHandled(TResponse)`** -- Marks the exception as handled and stores the replacement response.

If no handler calls `SetHandled`, the exception is re-thrown after all handlers and actions have run.

### Ordering by Exception Specificity

Exception handlers are ordered by `ExceptionDepth` -- the number of inheritance steps from the exception type up to `System.Exception`. Types with a higher depth (more derived) run first.

For example, given this exception hierarchy:

```
System.Exception                    (depth 0)
  └─ InvalidOperationException      (depth 1)
      └─ InsufficientStockException (depth 2)
```

If handlers exist for both `InsufficientStockException` and `Exception`, the `InsufficientStockException` handler runs first. If it calls `state.SetHandled(...)`, the `Exception` handler is skipped.

This ordering is determined at compile time by the source generator and baked into the generated catch block.

## IRequestExceptionAction&lt;TRequest, TException&gt;

An exception action observes an exception for side effects such as logging, metrics, or alerting. Unlike handlers, actions cannot convert the exception into a response.

```csharp
public interface IRequestExceptionAction<in TRequest, in TException>
    where TRequest : notnull
    where TException : Exception
{
    Task Execute(TRequest request, TException exception, CancellationToken cancellationToken);
}
```

Actions always run, even if an exception handler has already marked the exception as handled. This ensures that observability concerns (logging, metrics) fire regardless of whether the exception is recovered.

### Example: Logging Action

```csharp
using MDator;

public sealed class GetProductExceptionLoggingAction(
    ILogger<GetProductExceptionLoggingAction> logger)
    : IRequestExceptionAction<GetProduct, Exception>
{
    public Task Execute(GetProduct request, Exception exception, CancellationToken ct)
    {
        logger.LogError(exception,
            "Exception while handling GetProduct(Id={ProductId}): {Message}",
            request.Id, exception.Message);
        return Task.CompletedTask;
    }
}
```

By targeting `Exception` (the base type), this action observes all exceptions thrown during `GetProduct` handling, regardless of their specific type.

## Generated Exception Pipeline

The source generator wraps the `next()` call in a `try/catch(Exception)` block when exception handlers or actions are registered for a request type. Inside the catch block:

1. **Iterate handlers by specificity** (most-derived exception type first). For each handler whose exception type matches the caught exception, call `Handle`. If `state.Handled` becomes `true`, stop iterating handlers.
2. **Iterate actions.** For each action whose exception type matches the caught exception, call `Execute`. Actions always run regardless of whether a handler marked the exception as handled.
3. **Check state.** If `state.Handled` is `true`, return `state.Response`. Otherwise, re-throw the original exception.

In pseudocode, the generated pattern looks like:

```
try
{
    return await next();
}
catch (Exception ex)
{
    var state = new RequestExceptionHandlerState<TResponse>();

    // Handlers (most-derived first)
    if (ex is InsufficientStockException specific && !state.Handled)
        foreach handler: await handler.Handle(request, specific, state, ct);
    if (ex is Exception general && !state.Handled)
        foreach handler: await handler.Handle(request, general, state, ct);

    // Actions (always run)
    if (ex is InsufficientStockException specificAction)
        foreach action: await action.Execute(request, specificAction, ct);
    if (ex is Exception generalAction)
        foreach action: await action.Execute(request, generalAction, ct);

    if (state.Handled) return state.Response!;
    throw;
}
```

## Handler + Action Interaction

The following scenario shows how handlers and actions work together. Consider a stock reduction command that may throw `InsufficientStockException`:

```csharp
using MDator;

public record ReduceStock(Guid ProductId, int Quantity) : IRequest<ReduceStockResult>;
public record ReduceStockResult(bool Success, string Message);

// Exception handler: converts InsufficientStockException into an error result
public sealed class InsufficientStockExceptionHandler
    : IRequestExceptionHandler<ReduceStock, ReduceStockResult, InsufficientStockException>
{
    public Task Handle(
        ReduceStock request,
        InsufficientStockException exception,
        RequestExceptionHandlerState<ReduceStockResult> state,
        CancellationToken ct)
    {
        Console.WriteLine("[Handler] Caught InsufficientStockException, converting to error result");
        state.SetHandled(new ReduceStockResult(false, exception.Message));
        return Task.CompletedTask;
    }
}

// Exception action: logs ALL exceptions, regardless of whether they are handled
public sealed class StockExceptionLoggingAction
    : IRequestExceptionAction<ReduceStock, Exception>
{
    public Task Execute(ReduceStock request, Exception exception, CancellationToken ct)
    {
        Console.WriteLine($"[Action] Logged: {exception.GetType().Name} - {exception.Message}");
        return Task.CompletedTask;
    }
}
```

When `InsufficientStockException` is thrown:

1. **Handler runs first** (higher specificity). It calls `state.SetHandled(...)`, so no further handlers execute.
2. **Action runs next.** Even though the handler already marked the exception as handled, the logging action still fires.
3. **State is checked.** Since `state.Handled` is `true`, the generated code returns `state.Response` instead of re-throwing.

Console output:

```
[Handler] Caught InsufficientStockException, converting to error result
[Action] Logged: InsufficientStockException - Cannot reduce stock for product ...
```

The caller receives a `ReduceStockResult(false, ...)` instead of an unhandled exception.

## Important Notes

- **Requests with responses only.** Exception handling currently wraps requests that return a response (`IRequest<TResponse>`). Void requests (`IRequest`) do not have exception handlers or post-processors in the generated pipeline, since there is no `TResponse` to synthesize.

- **Exception type matching.** The exception type in a handler or action must match or be a base type of the thrown exception. If you register a handler for `InvalidOperationException`, it will catch `InvalidOperationException` and any subclass thereof, but not `ArgumentException`.

- **Actions always run.** Exception actions execute regardless of whether a handler has already marked the exception as handled. This guarantees that observability concerns fire consistently.

- **Multiple handlers per exception type.** If multiple handlers are registered for the same `(TRequest, TResponse, TException)` combination, they are iterated in registration order. Iteration stops as soon as one calls `state.SetHandled(...)`.

- **Specificity is compile-time.** The `ExceptionDepth` ordering is computed by the source generator by counting inheritance steps from the exception type to `System.Exception`. This ordering is baked into the generated catch block and cannot change at runtime.

---
**Previous:** [Pre/Post Processors](Pre-Post-Processors) | **Next:** [Configuration Reference](Configuration-Reference)
