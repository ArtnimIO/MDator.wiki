# Cross-Assembly Scenarios

## Overview

Real-world applications rarely keep all handlers in a single project. Feature modules, shared libraries, and clean architecture layers typically spread handlers across multiple assemblies. MDator fully supports multi-assembly setups with compile-time dispatch across assembly boundaries.

## How Multi-Assembly Works

Each assembly that references the MDator package (not just MDator.Abstractions) gets its own source generator run. The generator in each assembly independently:

1. Discovers handlers, behaviors, processors, and exception handlers in that assembly.
2. Emits `[assembly: KnownRequest(typeof(...))]` attributes for every request and notification type it discovers handlers for.
3. Emits its own `MDatorGeneratedRegistration` class with a `[ModuleInitializer]`.
4. Emits its own `GeneratedMediator` class.

At assembly load time, each module initializer appends its registration callback to `MDatorGeneratedHook.Registrations`. When `AddMDator()` runs in the composition root, it drains all accumulated callbacks in order:

```csharp
foreach (var register in MDatorGeneratedHook.Registrations)
{
    register(services, cfg);
}
```

This ensures that handlers from all assemblies are registered in DI. Every handler, behavior, processor, and exception handler from every participating assembly is available to the service provider.

## Cross-Assembly Compile-Time Dispatch

The generator in the consuming assembly (typically the host project) reads `[assembly: KnownRequest]` attributes from all directly referenced assemblies. For each discovered request type, it:

1. Resolves the type symbol and determines its kind (request with response, void, stream, or notification).
2. Extracts the response type from the request's `IRequest<TResponse>` or `IStreamRequest<TResponse>` interface.
3. Generates a `switch` case and a strongly-typed pipeline method (`SendCore_*`, `SendVoidCore_*`, `StreamCore_*`, or `PublishCore_*`).

The cross-assembly pipeline methods are nearly identical to same-assembly ones:

- The handler is resolved from DI via `GetRequiredService<IRequestHandler<TReq, TResp>>()`.
- Open behaviors declared in the consuming assembly are fused at compile time.
- Pre/post processors are resolved from DI with known type arguments.
- Runtime behaviors are chained (unless `FuseOnly` is set).

The only difference from same-assembly pipelines is that exception handler/action blocks are not generated for cross-assembly requests (the generator cannot see which exception types are handled in the originating assembly).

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

1. **Handler libraries reference `MDator`** (the full package, not just `MDator.Abstractions`). This triggers the source generator in each library, producing a `[ModuleInitializer]` that registers that library's handlers and emitting `[assembly: KnownRequest]` attributes.

2. **The composition root also references `MDator`** and calls `services.AddMDator()`. Its generator reads the `KnownRequest` attributes from the feature libraries and generates compile-time dispatch for all of them.

3. **Libraries that only define interfaces** (domain contracts, shared DTOs) can reference just `MDator.Abstractions` to avoid triggering the generator unnecessarily.

4. Dispatch for handlers in feature libraries goes through the same compile-time switch as same-assembly handlers -- no runtime reflection.

## KnownRequestAttribute

The `[assembly: KnownRequest]` attribute is emitted automatically by the generator for every handler it discovers. You do not need to apply it manually in most cases.

Manual use is available for request types whose closed generic form is never syntactically referenced in the consuming assembly:

```csharp
[assembly: MDator.KnownRequest(typeof(MyOpenRequest<int>))]
[assembly: MDator.KnownRequest(typeof(MyOpenRequest<string>))]
```

This tells the generator to include the specified request type in the generated `switch` statement even though no handler for it exists in the current assembly's source code.

```csharp
[AttributeUsage(AttributeTargets.Assembly, AllowMultiple = true, Inherited = false)]
public sealed class KnownRequestAttribute(Type requestType) : Attribute
{
    public Type RequestType { get; }
}
```

**Source:** `src/MDator.Abstractions/KnownRequestAttribute.cs`

## RuntimeDispatch Fallback

A `RuntimeDispatch` fallback remains for request types not advertised via `[assembly: KnownRequest]` -- for example, types loaded from plugins or constructed dynamically at runtime. It is functionally complete (supports pre/post processors, open behaviors, runtime behaviors, and notifications via `PublishFallback`).

**Performance:** the first call per `(TRequest, TResponse)` pair builds an Expression-tree thunk that closes the open generic and casts the request to its runtime type. Subsequent calls hit a `ConcurrentDictionary` lookup and invoke a strongly-typed delegate -- no `MakeGenericMethod`, no `MethodInfo.Invoke`, no `object[]` argument array allocation. The warm path is close to the compile-time switch in cost.

**Notifications:** unknown notification types route to `RuntimeDispatch.PublishFallback`, which resolves `INotificationHandler<T>` instances from DI for the runtime type and dispatches them through the active `INotificationPublisher`. Earlier MDator releases silently dropped these notifications by returning `Task.CompletedTask`; that is no longer the case.

**Source:** `src/MDator/RuntimeDispatch.cs`

## Remaining Limitations

- **Exception handlers** are not fused for cross-assembly requests. Use pipeline behaviors for cross-assembly exception handling.
- **Open generic handlers** cannot participate in the compile-time switch (`typeof()` cannot represent open generics). They always use the DI runtime path.

See [Known Limitations](Known-Limitations) for the full list.

---
**Previous:** [Generated Code Walkthrough](Generated-Code-Walkthrough) | **Next:** [API Reference](API-Reference)
