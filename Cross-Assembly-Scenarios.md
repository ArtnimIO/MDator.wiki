# Cross-Assembly Scenarios

## Overview

Real-world applications rarely keep all handlers in a single project. Feature modules, shared libraries, and clean architecture layers typically spread handlers across multiple assemblies. MDator supports multi-assembly setups, with some caveats around dispatch performance in the current version.

## How Multi-Assembly Works

Each assembly that references the MDator package (not just MDator.Abstractions) gets its own source generator run. The generator in each assembly independently:

1. Discovers handlers, behaviors, processors, and exception handlers in that assembly.
2. Emits its own `MDatorGeneratedRegistration` class with a `[ModuleInitializer]`.
3. Emits its own `GeneratedMediator` class covering only that assembly's handlers.

At assembly load time, each module initializer appends its registration callback to `MDatorGeneratedHook.Registrations`. When `AddMDator()` runs in the composition root, it drains all accumulated callbacks in order:

```csharp
foreach (var register in MDatorGeneratedHook.Registrations)
{
    register(services, cfg);
}
```

This ensures that handlers from all assemblies are registered in DI. Every handler, behavior, processor, and exception handler from every participating assembly is available to the service provider.

## The Cross-Assembly Dispatch Problem (v0.2)

While DI registration is comprehensive, compile-time dispatch has a limitation. The `GeneratedMediator` registered via `TryAdd` only knows about its own assembly's handlers:

```csharp
// Generated in each assembly's registration code
ServiceCollectionDescriptorExtensions.TryAdd(services,
    new ServiceDescriptor(typeof(IMediator), typeof(GeneratedMediator), lt));
```

Because `TryAdd` is used, whichever assembly's module initializer runs first "wins" -- its `GeneratedMediator` becomes the `IMediator` implementation. All subsequent assemblies' `GeneratedMediator` classes are discarded.

The problem: the "winning" mediator's compile-time `switch` only contains cases for request types defined in that assembly. In a typical application, the composition root project (e.g., the ASP.NET host) has few or no handlers -- they live in feature libraries. The host's `GeneratedMediator.Send<TResponse>()` switch has zero cases:

```csharp
public Task<TResponse> Send<TResponse>(IRequest<TResponse> request, CancellationToken ct)
{
    switch (request)
    {
        // No cases -- this assembly has no handlers.
        default:
            return SendUnknown<TResponse>(request, ct);
    }
}
```

Every request falls through to the `default` case.

## Runtime Fallback Path

The `default` case delegates to `RuntimeDispatch`, which provides DI-based fallback dispatch for request types not known at compile time.

`RuntimeDispatch` offers these fallback methods, called from generated code only:

| Method | Signature | Used when |
|---|---|---|
| `SendFallback<TResponse>` | `(IServiceProvider, MDatorConfiguration, IRequest<TResponse>, CancellationToken)` | `Send<TResponse>` switch has no matching case |
| `SendVoidFallback<TRequest>` | `(IServiceProvider, MDatorConfiguration, TRequest, CancellationToken)` | `Send<TRequest>` (void) switch has no matching case |
| `SendObjectFallback` | `(IServiceProvider, MDatorConfiguration, object, CancellationToken)` | `Send(object)` switch has no matching case |
| `StreamFallback<TResponse>` | `(IServiceProvider, MDatorConfiguration, IStreamRequest<TResponse>, CancellationToken)` | `CreateStream<TResponse>` switch has no matching case |
| `StreamObjectFallback` | `(IServiceProvider, MDatorConfiguration, object, CancellationToken)` | `CreateStream(object)` switch has no matching case |

Each fallback method:

1. Uses `MakeGenericMethod` (cached per `MethodInfo`) to close the generic dispatch over the actual request type.
2. Resolves the handler from `IServiceProvider` via `GetRequiredService<IRequestHandler<TRequest, TResponse>>()`.
3. Builds the inner pipeline (pre-processors, handler, post-processors).
4. Chains open behaviors from `cfg.OpenBehaviorTypes` (populated by generated module initializer code).
5. Chains runtime behaviors from `GetServices<IPipelineBehavior<,>>()` (unless `FuseOnly` is set).
6. Executes the pipeline.

The fallback path is functionally complete -- it supports the full pipeline including pre/post processors, open behaviors, and runtime behaviors. The tradeoff is a one-time `MakeGenericMethod` call per request type and the standard DI service resolution instead of compile-time direct dispatch.

**Source:** `src/MDator/RuntimeDispatch.cs`

## The Handler Library Pattern

The recommended project structure for multi-assembly applications:

```
MyApp.sln
  src/
    MyApp.Host/              <-- Composition root, calls AddMDator()
      References: MDator, MyApp.Feature.Orders, MyApp.Feature.Users
    MyApp.Feature.Orders/    <-- Feature library with handlers
      References: MDator      <-- NOT just Abstractions
    MyApp.Feature.Users/     <-- Another feature library
      References: MDator
    MyApp.Domain/            <-- Shared domain types (no handlers)
      References: MDator.Abstractions
```

Key points:

1. **Handler libraries reference `MDator`** (the full package, not just `MDator.Abstractions`). This triggers the source generator in each library, producing a `[ModuleInitializer]` that registers that library's handlers.

2. **The composition root also references `MDator`** and calls `services.AddMDator()`. This drains all registration callbacks from all loaded assemblies.

3. **Libraries that only define interfaces** (domain contracts, shared DTOs) can reference just `MDator.Abstractions` to avoid triggering the generator unnecessarily.

4. Dispatch for handlers in feature libraries goes through the runtime fallback path, which is functionally complete but uses DI resolution instead of the compile-time switch.

## KnownRequestAttribute

For request types that are not syntactically referenced in the consuming assembly but should be included in the compile-time dispatch switch, use `[assembly: KnownRequest]`:

```csharp
[assembly: MDator.KnownRequest(typeof(GetUser))]
[assembly: MDator.KnownRequest(typeof(CreateOrder))]
```

This attribute tells the source generator to include the specified request type in the generated `switch` statement, even if the type is not directly referenced in the assembly's source code. This is useful in cross-assembly scenarios where you want the host project's mediator to have compile-time dispatch for specific request types from referenced libraries.

Without this attribute, such requests fall through to the runtime DI fallback path, which works correctly but is slower than the generated switch.

```csharp
[AttributeUsage(AttributeTargets.Assembly, AllowMultiple = true, Inherited = false)]
public sealed class KnownRequestAttribute(Type requestType) : Attribute
{
    public Type RequestType { get; }
}
```

**Source:** `src/MDator.Abstractions/KnownRequestAttribute.cs`

## Future Direction

The current cross-assembly dispatch model works correctly for all scenarios but falls back to DI-based resolution for handlers in other assemblies. A planned improvement would have the generator in the host project scan referenced assembly symbols for handler implementations:

- The host project's generator already has access to the full Roslyn `Compilation`, which includes type information from all referenced assemblies.
- By scanning `compilation.SourceModule.ReferencedAssemblySymbols` for types implementing `IRequestHandler<,>` and other handler interfaces, the host assembly's generated switch could become comprehensive.
- Each feature assembly would still generate DI registrations for its own handlers (for service resolution), but the host's mediator would have compile-time dispatch paths for all known request types across the entire application.
- This would preserve MDator's zero-reflection, compile-time dispatch promise even in multi-assembly architectures.

Until this enhancement is implemented, the runtime fallback path provides correct behavior with standard DI-based performance characteristics.

---
**Previous:** [Generated Code Walkthrough](Generated-Code-Walkthrough) | **Next:** [API Reference](API-Reference)
