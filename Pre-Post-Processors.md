# Pre/Post Processors

## Overview

Pre-processors run before the handler; post-processors run after a successful response. Both execute inside the innermost pipeline scope -- all behaviors have already entered by the time processors fire. This makes them ideal for concerns that should be as close to the handler as possible, such as audit logging, input normalization, or response enrichment.

## IRequestPreProcessor&lt;TRequest&gt;

A pre-processor runs immediately before the handler is invoked. Its signature:

```csharp
public interface IRequestPreProcessor<in TRequest>
{
    Task Process(TRequest request, CancellationToken cancellationToken);
}
```

Common uses include audit logging, input normalization, timing instrumentation, and request validation that does not fit into a behavior.

### Example: Timing Pre-Processor

```csharp
using MDator;

public sealed class TimingPreProcessor<TRequest>(ILogger<TimingPreProcessor<TRequest>> logger)
    : IRequestPreProcessor<TRequest>
{
    public Task Process(TRequest request, CancellationToken cancellationToken)
    {
        logger.LogDebug("Processing {RequestType} at {Timestamp}",
            typeof(TRequest).Name, DateTime.UtcNow);
        return Task.CompletedTask;
    }
}
```

A more targeted pre-processor locks onto a specific request type:

```csharp
using MDator;

public sealed class CreateProductTimingPreProcessor(
    ILogger<CreateProductTimingPreProcessor> logger)
    : IRequestPreProcessor<CreateProductCommand>
{
    public Task Process(CreateProductCommand request, CancellationToken ct)
    {
        logger.LogDebug("Processing CreateProductCommand at {Timestamp}: Name={Name}, Sku={Sku}",
            DateTime.UtcNow, request.Name, request.Sku);
        return Task.CompletedTask;
    }
}
```

## IRequestPostProcessor&lt;TRequest, TResponse&gt;

A post-processor runs after the handler has produced a response successfully. If the handler throws an exception, the post-processor does not execute.

```csharp
public interface IRequestPostProcessor<in TRequest, in TResponse>
{
    Task Process(TRequest request, TResponse response, CancellationToken cancellationToken);
}
```

Common uses include response enrichment, audit completion logging, cache population, and metrics recording.

### Example: Response Enrichment Post-Processor

```csharp
using MDator;

public sealed class CreateProductPostProcessor(
    ILogger<CreateProductPostProcessor> logger)
    : IRequestPostProcessor<CreateProductCommand, Product>
{
    public Task Process(CreateProductCommand request, Product response, CancellationToken ct)
    {
        logger.LogDebug("Product created: Id={ProductId}, Name={Name}, Sku={Sku}",
            response.Id, response.Name, response.Sku);
        return Task.CompletedTask;
    }
}
```

## Execution Order in the Pipeline

Pre-processors and post-processors are embedded inside the innermost delegate of the generated pipeline. The full execution flow looks like this:

```
Request arrives
  |
  v
Behavior 1 (outermost) -->
  Behavior 2 -->
    [ PreProcessor(s) --> Handler --> PostProcessor(s) ]
  <-- Behavior 2 returns
<-- Behavior 1 returns
  |
  v
Response returned to caller
```

In generated code, the innermost `next` delegate does the following in sequence:

1. Iterate all `IRequestPreProcessor<TRequest>` instances, calling `Process` on each.
2. Call `handler.Handle(request, ct)` and capture the response.
3. Iterate all `IRequestPostProcessor<TRequest, TResponse>` instances, calling `Process` on each with the response.
4. Return the response.

Only then does the delegate return control to the surrounding behaviors.

### Example: Combined Pre + Post on the Same Request

```csharp
using MDator;

public record SaveItem(string Name, decimal Price) : IRequest<SaveItemResult>;
public record SaveItemResult(Guid Id, string Name);

// Pre-processor: validate and log before handling
public sealed class SaveItemAuditPreProcessor : IRequestPreProcessor<SaveItem>
{
    public Task Process(SaveItem request, CancellationToken ct)
    {
        Console.WriteLine($"[Pre] About to save: {request.Name} @ {request.Price:C}");
        return Task.CompletedTask;
    }
}

// Post-processor: log the outcome after handling
public sealed class SaveItemAuditPostProcessor
    : IRequestPostProcessor<SaveItem, SaveItemResult>
{
    public Task Process(SaveItem request, SaveItemResult response, CancellationToken ct)
    {
        Console.WriteLine($"[Post] Saved successfully: Id={response.Id}, Name={response.Name}");
        return Task.CompletedTask;
    }
}
```

When `mediator.Send(new SaveItem("Widget", 9.99m))` executes, the console output follows this order:

```
[Pre] About to save: Widget @ $9.99
[Post] Saved successfully: Id=..., Name=Widget
```

Any pipeline behaviors wrapping the request would see their entry/exit logging around this entire block.

## How They Are Registered

The source generator discovers pre-processors and post-processors during its class scan, categorizing them as `HandlerKind.PreProcessor` and `HandlerKind.PostProcessor` respectively. They are registered into the DI container by the generated `[ModuleInitializer]` just like handlers and behaviors.

Multiple pre-processors and post-processors per request type are supported. When multiple are registered, they execute in registration order (the order they are discovered and added to the service collection).

At emit time, the generator checks whether any pre-processors or post-processors exist for a given request type. If they do, the generated `SendCore_*` method resolves them via `GetServices<IRequestPreProcessor<TRequest>>()` and `GetServices<IRequestPostProcessor<TRequest, TResponse>>()`.

## Void Requests and Pre-Processors

Pre-processors work with void requests (`IRequest` without a response type). The generated `SendVoidCore_*` methods resolve and call pre-processors in the same way as response-bearing requests:

```csharp
public record AuditEvent(string Action) : IRequest;

public sealed class AuditEventPreProcessor : IRequestPreProcessor<AuditEvent>
{
    public Task Process(AuditEvent request, CancellationToken ct)
    {
        Console.WriteLine($"[Pre] Audit: {request.Action}");
        return Task.CompletedTask;
    }
}
```

Post-processors require a `TResponse` type parameter, so they only apply to requests that return a response. Void requests (`IRequest`) do not have post-processors -- there is no response value to process.

---
**Previous:** [Streaming](Streaming) | **Next:** [Exception Handling](Exception-Handling)
