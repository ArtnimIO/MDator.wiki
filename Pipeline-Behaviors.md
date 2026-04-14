# Pipeline Behaviors

## Overview

Pipeline behaviors are middleware for the mediator pattern. They wrap request handlers, allowing cross-cutting concerns -- logging, validation, transactions, caching -- to be composed around any request without modifying the handler itself.

MDator supports two kinds of pipeline behaviors:

| Kind | Declaration | Resolution | Performance |
|---|---|---|---|
| **Open (compile-time fused)** | `[assembly: OpenBehavior(typeof(MyBehavior<,>))]` | Generator fuses closed generic construction into each pipeline method | No `MakeGenericType`, no runtime generic closure |
| **Closed (runtime)** | Implement `IPipelineBehavior<TRequest, TResponse>` for a specific pair | Resolved via `sp.GetServices<IPipelineBehavior<TReq, TResp>>()` at runtime | Standard DI resolution cost |

Open behaviors are MDator's key differentiator over MediatR. The source generator reads the assembly-level attributes at compile time and emits concrete, fully-typed pipeline code for every request -- no reflection needed at runtime.

## Open Behaviors (Compile-Time Fused)

Declare open behaviors with the `[assembly: OpenBehavior]` attribute so the source generator can see them at compile time.

**Complete example -- logging behavior:**

```csharp
using MDator;

[assembly: MDator.OpenBehavior(typeof(LoggingBehavior<,>), Order = 0)]

public class LoggingBehavior<TRequest, TResponse> : IPipelineBehavior<TRequest, TResponse>
    where TRequest : notnull
{
    private readonly ILogger<LoggingBehavior<TRequest, TResponse>> _logger;

    public LoggingBehavior(ILogger<LoggingBehavior<TRequest, TResponse>> logger)
        => _logger = logger;

    public async Task<TResponse> Handle(
        TRequest request,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken cancellationToken)
    {
        _logger.LogInformation("Handling {RequestType}", typeof(TRequest).Name);
        var response = await next();
        _logger.LogInformation("Handled {RequestType}", typeof(TRequest).Name);
        return response;
    }
}
```

**Complete example -- validation behavior with FluentValidation:**

```csharp
using FluentValidation;
using MDator;

[assembly: MDator.OpenBehavior(typeof(ValidationBehavior<,>), Order = 1)]

public class ValidationBehavior<TRequest, TResponse> : IPipelineBehavior<TRequest, TResponse>
    where TRequest : notnull
{
    private readonly IEnumerable<IValidator<TRequest>> _validators;

    public ValidationBehavior(IEnumerable<IValidator<TRequest>> validators)
        => _validators = validators;

    public async Task<TResponse> Handle(
        TRequest request,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken cancellationToken)
    {
        var context = new ValidationContext<TRequest>(request);
        var failures = _validators
            .Select(v => v.Validate(context))
            .SelectMany(result => result.Errors)
            .Where(f => f is not null)
            .ToList();

        if (failures.Count > 0)
            throw new ValidationException(failures);

        return await next();
    }
}
```

### The OpenBehavior Attribute

```csharp
[AttributeUsage(AttributeTargets.Assembly, AllowMultiple = true, Inherited = false)]
public sealed class OpenBehaviorAttribute(Type behaviorType) : Attribute
{
    public Type BehaviorType { get; }
    public int Order { get; set; }  // default: 0
}
```

- **Target** -- `AttributeTargets.Assembly`. Placed at the assembly level, typically in a `GlobalUsings.cs` or dedicated `AssemblyAttributes.cs` file.
- **AllowMultiple** -- `true`. You can declare as many open behaviors as needed.
- **BehaviorType** -- The open-generic behavior type, e.g. `typeof(LoggingBehavior<,>)`. Must implement `IPipelineBehavior<TRequest, TResponse>` (or `IStreamPipelineBehavior<TRequest, TResponse>` for stream pipelines).
- **Order** -- Controls the nesting position in the pipeline. Defaults to 0.

### Ordering

Lower `Order` values run **outermost** (closer to the caller). The chain forms a nested structure:

```
Caller
  -> LoggingBehavior (Order = 0)     -- outermost
       -> ValidationBehavior (Order = 1)
            -> Handler               -- innermost
       <- ValidationBehavior
  <- LoggingBehavior
Caller
```

When multiple behaviors share the same `Order` value, they are sorted by type name for deterministic ordering.

**Example declaration:**

```csharp
[assembly: MDator.OpenBehavior(typeof(LoggingBehavior<,>), Order = 0)]
[assembly: MDator.OpenBehavior(typeof(ValidationBehavior<,>), Order = 1)]
[assembly: MDator.OpenBehavior(typeof(TransactionBehavior<,>), Order = 2)]
```

### How Fusing Works

For each request type, the source generator emits a pipeline method that constructs closed generic versions of every open behavior. For example, given `GetUser : IRequest<User>` and the behaviors above, the generated `SendCore_GetUser` method contains code equivalent to:

```csharp
// Generated code (simplified):
private async Task<User> SendCore_GetUser(GetUser request, CancellationToken ct)
{
    var logging = _sp.GetRequiredService<LoggingBehavior<GetUser, User>>();
    var validation = _sp.GetRequiredService<ValidationBehavior<GetUser, User>>();
    var handler = _sp.GetRequiredService<GetUserHandler>();

    return await logging.Handle(request, () =>
        validation.Handle(request, () =>
            handler.Handle(request, ct), ct), ct);
}
```

The critical point: `LoggingBehavior<GetUser, User>` is a concrete closed generic resolved by type -- there is no `MakeGenericType` call, no runtime generic closure, no allocation beyond what the behaviors themselves require. The generator has already "closed" the generics at compile time.

## Closed Behaviors (Runtime)

Non-generic behaviors targeting a specific `(TRequest, TResponse)` pair are resolved at runtime via DI. These are useful for request-specific cross-cutting concerns.

**Example:**

```csharp
using MDator;

public sealed class GetUserCacheBehavior : IPipelineBehavior<GetUser, User>
{
    private readonly IMemoryCache _cache;

    public GetUserCacheBehavior(IMemoryCache cache) => _cache = cache;

    public async Task<User> Handle(
        GetUser request,
        RequestHandlerDelegate<User> next,
        CancellationToken cancellationToken)
    {
        var key = $"user:{request.Id}";
        if (_cache.TryGetValue(key, out User? cached))
            return cached!;

        var user = await next();
        _cache.Set(key, user, TimeSpan.FromMinutes(5));
        return user;
    }
}
```

The source generator discovers closed behaviors during its class scan and registers them under `IPipelineBehavior<TRequest, TResponse>` in the DI container. At runtime, the generated pipeline enumerates `sp.GetServices<IPipelineBehavior<GetUser, User>>()` and chains any found behaviors after the fused open behaviors.

You can also register closed behaviors at runtime for behaviors that live in assemblies the generator did not scan, or that you want to enable conditionally:

```csharp
services.AddMDator(cfg =>
{
    cfg.AddBehavior<MyClosedBehavior>();
});
```

## The RequestHandlerDelegate

`RequestHandlerDelegate<TResponse>` is the delegate that represents the next step in the pipeline:

```csharp
public delegate Task<TResponse> RequestHandlerDelegate<TResponse>();
```

When you call `await next()` inside a behavior, you advance to the next behavior in the chain, or to the handler itself if there are no more behaviors. This is the same pattern used by ASP.NET Core middleware.

The delegate captures the request and cancellation token in its closure, so the behavior only needs to call `next()` with no arguments. You can:

- **Short-circuit** by returning without calling `next()` (e.g., returning a cached response).
- **Modify the response** by awaiting `next()` and transforming the result.
- **Wrap in error handling** by surrounding `next()` with try/catch.

## FuseOnly Mode

For maximum performance, you can suppress the runtime `GetServices<IPipelineBehavior<,>>()` enumeration entirely:

```csharp
services.AddMDator(cfg =>
{
    cfg.FuseOnly = true;
});
```

With `FuseOnly = true`:

- Only behaviors declared via `[assembly: OpenBehavior]` execute.
- The per-request `GetServices` enumeration is eliminated, removing its allocation cost.
- Runtime-added closed behaviors (whether discovered by the generator or added via `cfg.AddBehavior`) are ignored.
- You get fully compile-time fused pipelines with the absolute minimum overhead.

Use `FuseOnly` when you control all behaviors via open behavior attributes and want to guarantee that no unexpected behaviors can be injected at runtime.

## Behavior Registration Details

Open and closed behaviors are registered differently to prevent double execution:

- **Open behaviors** are registered under their **own open-generic type only** (e.g., `LoggingBehavior<,>`), NOT under `IPipelineBehavior<,>`. The fused code path resolves them by their concrete implementation type. This prevents them from also being picked up by the runtime `GetServices<IPipelineBehavior<,>>()` enumeration, which would cause them to execute twice.

- **Closed behaviors** are registered under `IPipelineBehavior<TRequest, TResponse>` so the runtime enumeration picks them up. They are not fused into the generated code.

This design means a behavior is either fused (open + attribute) or runtime-resolved (closed), never both.

## Common Patterns

### Logging

Log request entry/exit and timing. Order 0 (outermost) ensures all other behaviors and the handler are wrapped.

```csharp
[assembly: MDator.OpenBehavior(typeof(LoggingBehavior<,>), Order = 0)]

public class LoggingBehavior<TRequest, TResponse> : IPipelineBehavior<TRequest, TResponse>
    where TRequest : notnull
{
    private readonly ILogger<LoggingBehavior<TRequest, TResponse>> _logger;

    public LoggingBehavior(ILogger<LoggingBehavior<TRequest, TResponse>> logger) => _logger = logger;

    public async Task<TResponse> Handle(
        TRequest request, RequestHandlerDelegate<TResponse> next, CancellationToken ct)
    {
        var sw = Stopwatch.StartNew();
        _logger.LogInformation("-> {Request}", typeof(TRequest).Name);
        var response = await next();
        _logger.LogInformation("<- {Request} ({Elapsed}ms)", typeof(TRequest).Name, sw.ElapsedMilliseconds);
        return response;
    }
}
```

### Validation

Validate the request before it reaches the handler. Typically ordered after logging so validation failures are logged.

```csharp
[assembly: MDator.OpenBehavior(typeof(ValidationBehavior<,>), Order = 1)]
```

See the [full validation example](#open-behaviors-compile-time-fused) above.

### Transaction

Wrap the handler in a database transaction. Ordered after validation so invalid requests never open a transaction.

```csharp
[assembly: MDator.OpenBehavior(typeof(TransactionBehavior<,>), Order = 2)]

public class TransactionBehavior<TRequest, TResponse> : IPipelineBehavior<TRequest, TResponse>
    where TRequest : notnull
{
    private readonly MyDbContext _db;

    public TransactionBehavior(MyDbContext db) => _db = db;

    public async Task<TResponse> Handle(
        TRequest request, RequestHandlerDelegate<TResponse> next, CancellationToken ct)
    {
        await using var tx = await _db.Database.BeginTransactionAsync(ct);
        var response = await next();
        await tx.CommitAsync(ct);
        return response;
    }
}
```

### Caching

Caching is typically request-specific (different cache keys, TTLs, etc.), making it a good fit for a closed behavior:

```csharp
public sealed class GetProductCacheBehavior : IPipelineBehavior<GetProduct, Product>
{
    private readonly IDistributedCache _cache;

    public GetProductCacheBehavior(IDistributedCache cache) => _cache = cache;

    public async Task<Product> Handle(
        GetProduct request, RequestHandlerDelegate<Product> next, CancellationToken ct)
    {
        var key = $"product:{request.Id}";
        var cached = await _cache.GetStringAsync(key, ct);
        if (cached is not null)
            return JsonSerializer.Deserialize<Product>(cached)!;

        var product = await next();
        await _cache.SetStringAsync(key, JsonSerializer.Serialize(product),
            new DistributedCacheEntryOptions { AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(10) }, ct);
        return product;
    }
}
```

---
**Previous:** [Notifications](Notifications) | **Next:** [Streaming](Streaming)
