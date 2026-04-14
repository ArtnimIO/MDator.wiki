# Streaming

## Overview

Streaming requests produce an `IAsyncEnumerable<TResponse>` instead of a single response. This is useful for scenarios where a handler generates a sequence of values over time -- server-sent events, large dataset iteration, real-time feeds, or any situation where the caller should process items as they arrive rather than waiting for a complete result.

Streaming requests are dispatched via `ISender.CreateStream` and follow the same source-generated pipeline pattern as regular requests: the generator emits a `StreamCore_*` method per stream request type with fused open behaviors and optional runtime behavior enumeration.

## Defining Stream Requests

A stream request is a type that implements `IStreamRequest<TResponse>`:

```csharp
public interface IStreamRequest<out TResponse>;
```

The corresponding handler implements `IStreamRequestHandler<TRequest, TResponse>`:

```csharp
public interface IStreamRequestHandler<in TRequest, out TResponse>
    where TRequest : IStreamRequest<TResponse>
{
    IAsyncEnumerable<TResponse> Handle(TRequest request, CancellationToken cancellationToken);
}
```

Here is a complete stream request and handler that yields a counted sequence:

```csharp
using System.Runtime.CompilerServices;
using MDator;

public record CountStream(int To) : IStreamRequest<int>;

public sealed class CountStreamHandler : IStreamRequestHandler<CountStream, int>
{
    public async IAsyncEnumerable<int> Handle(
        CountStream request,
        [EnumeratorCancellation] CancellationToken ct)
    {
        for (var i = 1; i <= request.To; i++)
        {
            await Task.Delay(100, ct); // simulate async work
            yield return i;
        }
    }
}
```

Note the `[EnumeratorCancellation]` attribute on the `CancellationToken` parameter. This is required by the compiler when an `async IAsyncEnumerable<T>` method accepts a cancellation token, so that callers using `WithCancellation()` or `await foreach` can propagate cancellation correctly.

## Consuming Streams

Use `ISender.CreateStream` to begin a streaming request. The strongly-typed overload infers `TResponse` from the request type:

```csharp
await foreach (var n in mediator.CreateStream(new CountStream(5)))
{
    Console.WriteLine(n); // 1, 2, 3, 4, 5
}
```

There is also an object-typed overload for dynamic dispatch scenarios, which returns `IAsyncEnumerable<object?>`:

```csharp
object request = new CountStream(10);
await foreach (var item in mediator.CreateStream(request))
{
    Console.WriteLine(item);
}
```

The object-typed overload uses a generated type switch internally -- the same pattern as `Send(object)`. If the stream request type was discovered at compile time, dispatch is direct. Otherwise, it falls back to runtime resolution.

## Stream Pipeline Behaviors

Stream pipeline behaviors wrap the stream handler for cross-cutting concerns such as logging, metrics, or filtering. The delegate type and behavior interface are:

```csharp
public delegate IAsyncEnumerable<TResponse> StreamHandlerDelegate<TResponse>();

public interface IStreamPipelineBehavior<in TRequest, TResponse>
    where TRequest : IStreamRequest<TResponse>
{
    IAsyncEnumerable<TResponse> Handle(
        TRequest request,
        StreamHandlerDelegate<TResponse> next,
        CancellationToken cancellationToken);
}
```

### Example: Stream Logging Behavior

```csharp
using System.Runtime.CompilerServices;
using MDator;

public class StreamLoggingBehavior<TRequest, TResponse>
    : IStreamPipelineBehavior<TRequest, TResponse>
    where TRequest : IStreamRequest<TResponse>
{
    public async IAsyncEnumerable<TResponse> Handle(
        TRequest request,
        StreamHandlerDelegate<TResponse> next,
        [EnumeratorCancellation] CancellationToken cancellationToken)
    {
        Console.WriteLine($"[Stream] Starting {typeof(TRequest).Name}");
        var count = 0;

        await foreach (var item in next().WithCancellation(cancellationToken))
        {
            count++;
            yield return item;
        }

        Console.WriteLine($"[Stream] Completed {typeof(TRequest).Name}: {count} items yielded");
    }
}
```

### Registering Open Stream Behaviors

Open stream behaviors use the same `[assembly: OpenBehavior]` attribute as request behaviors. The source generator inspects whether the attributed type implements `IStreamPipelineBehavior<,>` or `IPipelineBehavior<,>` and fuses it into the appropriate pipeline:

```csharp
[assembly: MDator.OpenBehavior(typeof(StreamLoggingBehavior<,>), Order = 0)]
```

A single `[assembly: OpenBehavior]` declaration can cover both request and stream behaviors if the type implements both interfaces, though in practice most behaviors target one or the other.

`Order` controls nesting: lower values run outermost (closest to the caller), higher values run closer to the handler.

### Closed Stream Behaviors

Non-generic stream behaviors targeting a specific `(TRequest, TResponse)` pair are discovered by the generator and registered under `IStreamPipelineBehavior<TRequest, TResponse>`. They are resolved at runtime via `IServiceProvider.GetServices<>()` unless `FuseOnly` mode is enabled.

## Generated Stream Dispatch

The source generator emits a `StreamCore_*` method for each discovered stream request type. The generated pattern mirrors request pipelines:

1. **Resolve the handler** from the service provider.
2. **Create the innermost delegate** that calls `handler.Handle(request, ct)`.
3. **Chain fused open behaviors** (from `[assembly: OpenBehavior]` declarations) by wrapping the delegate, outermost first.
4. **Chain runtime behaviors** (unless `FuseOnly` is enabled) by iterating `GetServices<IStreamPipelineBehavior<TReq, TResp>>()`.
5. **Return `next()`** -- the outermost behavior's `IAsyncEnumerable<TResponse>`.

The `CreateStream<TResponse>` method uses a compile-time `switch` to route each `IStreamRequest<TResponse>` to its corresponding `StreamCore_*` method, just as `Send<TResponse>` routes to `SendCore_*`.

## SSE / Web API Streaming

MDator's streaming integrates naturally with ASP.NET Core minimal APIs. When an endpoint returns `IAsyncEnumerable<T>`, ASP.NET Core automatically streams the response -- enabling server-sent events (SSE) and chunked transfer encoding with no extra infrastructure.

### Example: Streaming Endpoint

```csharp
using System.Runtime.CompilerServices;
using MDator;

public record StreamProductsQuery() : IStreamRequest<Product>;

public sealed class StreamProductsHandler(IProductRepository repo)
    : IStreamRequestHandler<StreamProductsQuery, Product>
{
    public async IAsyncEnumerable<Product> Handle(
        StreamProductsQuery request,
        [EnumeratorCancellation] CancellationToken ct)
    {
        var products = await repo.GetAllAsync(ct: ct);
        foreach (var product in products)
        {
            yield return product;
        }
    }
}

public static class StreamProductsEndpoint
{
    public static void Map(RouteGroupBuilder group)
    {
        group.MapGet("/stream", (IMediator mediator) =>
        {
            async IAsyncEnumerable<Product> Stream(
                [EnumeratorCancellation] CancellationToken ct = default)
            {
                await foreach (var product in mediator.CreateStream(
                    new StreamProductsQuery(), ct))
                {
                    yield return product;
                }
            }
            return Stream();
        });
    }
}
```

The WebApi sample project demonstrates this pattern with both product streaming and stock alert streaming endpoints. See [Samples Walkthrough](Samples-Walkthrough) for a full tour of the sample applications.

---
**Previous:** [Pipeline Behaviors](Pipeline-Behaviors) | **Next:** [Pre/Post Processors](Pre-Post-Processors)
