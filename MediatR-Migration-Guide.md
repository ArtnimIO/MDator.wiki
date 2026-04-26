# MediatR Migration Guide

## Overview

MDator is source-level identical to MediatR v12. Every interface, delegate, and struct has the same name, the same generic parameters, and the same semantics -- just in the `MDator` namespace instead of `MediatR`. Migration is a namespace change plus one structural change: open behaviors move from fluent registration to assembly-level attributes.

## Step-by-Step Migration

### Step 1: Replace Package References

Remove MediatR packages and add MDator.

```diff
- <PackageReference Include="MediatR" Version="12.*" />
- <PackageReference Include="MediatR.Extensions.Microsoft.DependencyInjection" Version="12.*" />
+ <PackageReference Include="MDator" Version="0.2.4" />
```

Handler libraries that only define interfaces and handlers (no registration) can reference just the abstractions:

```xml
<PackageReference Include="MDator.Abstractions" Version="0.2.4" />
```

### Step 2: Namespace Find-Replace

In every `.cs` file:

```diff
- using MediatR;
+ using MDator;
```

A project-wide find-replace handles this in seconds. No other using directives are needed -- `MDator` contains all the same types.

### Step 3: Update Registration

In your composition root (typically `Program.cs` or `Startup.cs`):

```diff
- services.AddMediatR(cfg => cfg.RegisterServicesFromAssemblyContaining<Program>());
+ services.AddMDator();
```

`AddMDator()` with no callback is the right form for most migrations. The source generator already discovered all handlers at build time, so no scanning configuration is needed at runtime. (If you keep the `RegisterServicesFromAssemblyContaining<T>` call, the `MDATOR0001` analyzer will flag it -- see Step 5.)

### Step 4: Convert Open Behaviors

This is the most significant change. MediatR registers open behaviors via fluent calls in the configure lambda. MDator requires assembly-level attributes so the source generator can see them at compile time.

```diff
- services.AddMediatR(cfg =>
- {
-     cfg.AddOpenBehavior(typeof(LoggingBehavior<,>));
-     cfg.AddOpenBehavior(typeof(ValidationBehavior<,>));
- });
+ [assembly: MDator.OpenBehavior(typeof(LoggingBehavior<,>), Order = 0)]
+ [assembly: MDator.OpenBehavior(typeof(ValidationBehavior<,>), Order = 1)]
+
+ services.AddMDator();
```

Place the `[assembly: ...]` attributes at the top of any `.cs` file in the project (commonly `Program.cs` or a dedicated `AssemblyAttributes.cs`).

The `Order` property controls nesting: lower values run outermost (closest to the caller). This replaces MediatR's implicit ordering based on the order of `AddOpenBehavior` calls.

### Step 5: Assembly Scanning

MediatR's `RegisterServicesFromAssemblies`, `RegisterServicesFromAssembly`, and `RegisterServicesFromAssemblyContaining<T>` still compile in MDator as source-compatibility shims, but they have **no effect** -- handler discovery is driven by the source generator scanning the consuming compilation directly. The shims exist purely so MediatR config code keeps building during migration.

```csharp
// Compiles, but does nothing. The MDATOR0001 analyzer flags this at Info
// severity so migrators can find and remove the call.
cfg.RegisterServicesFromAssemblies(
    typeof(Program).Assembly,
    typeof(MyHandler).Assembly);
```

The recommended action is to remove these calls during migration. The analyzer surfaces them in the IDE as a hint without breaking `TreatWarningsAsErrors` builds.

### Step 6: RegisterGenericHandlers

MediatR v12's `cfg.RegisterGenericHandlers = true` is a source-compatibility marker in MDator. The source generator discovers open generic handlers automatically. You can leave the property set or remove it:

```csharp
// Compiles, but has no effect -- open generics are always discovered.
cfg.RegisterGenericHandlers = true;
```

### Step 7: Build and Verify

```bash
dotnet build
```

After a successful build, verify that the source generator produced output:

```
obj/Debug/net9.0/generated/
  MDator.SourceGenerator/
    MDator.SourceGenerator.MDatorIncrementalGenerator/
      MDatorGenerated.g.cs
```

In your IDE, you can also use "Go To Definition" on `IMediator` to see the generated `GeneratedMediator` class listed alongside the interface definition.

## API Compatibility Matrix

Every MediatR v12 interface has an identical counterpart in MDator under the `MDator` namespace:

| MediatR v12 | MDator | Notes |
|---|---|---|
| `IRequest<TResponse>` | `IRequest<TResponse>` | Identical |
| `IRequest` | `IRequest` | Void request (no response) |
| `IRequestHandler<TRequest, TResponse>` | `IRequestHandler<TRequest, TResponse>` | Identical |
| `IRequestHandler<TRequest>` | `IRequestHandler<TRequest>` | Void handler |
| `INotification` | `INotification` | Identical |
| `INotificationHandler<TNotification>` | `INotificationHandler<TNotification>` | Identical |
| `IMediator` | `IMediator` | Identical |
| `ISender` | `ISender` | Identical |
| `IPublisher` | `IPublisher` | Identical |
| `IPipelineBehavior<TRequest, TResponse>` | `IPipelineBehavior<TRequest, TResponse>` | Identical |
| `IStreamRequest<TResponse>` | `IStreamRequest<TResponse>` | Identical |
| `IStreamRequestHandler<TRequest, TResponse>` | `IStreamRequestHandler<TRequest, TResponse>` | Identical |
| `IStreamPipelineBehavior<TRequest, TResponse>` | `IStreamPipelineBehavior<TRequest, TResponse>` | Identical |
| `IRequestPreProcessor<TRequest>` | `IRequestPreProcessor<TRequest>` | Identical |
| `IRequestPostProcessor<TRequest, TResponse>` | `IRequestPostProcessor<TRequest, TResponse>` | Identical |
| `IRequestExceptionHandler<TRequest, TResponse, TException>` | `IRequestExceptionHandler<TRequest, TResponse, TException>` | Identical |
| `IRequestExceptionAction<TRequest, TException>` | `IRequestExceptionAction<TRequest, TException>` | Identical |
| `Unit` | `Unit` | Identical |
| `RequestHandlerDelegate<TResponse>` | `RequestHandlerDelegate<TResponse>` | Identical |
| `StreamHandlerDelegate<TResponse>` | `StreamHandlerDelegate<TResponse>` | Identical |
| `INotificationPublisher` | `INotificationPublisher` | Identical |
| `NotificationHandlerExecutor` | `NotificationHandlerExecutor` | Identical (struct) |
| `RequestExceptionHandlerState<TResponse>` | `RequestExceptionHandlerState<TResponse>` | Identical |

## What Changed

While the API surface is identical, there are behavioral differences between MediatR and MDator:

### 1. Open behaviors: attributes vs fluent registration

MediatR uses `cfg.AddOpenBehavior(typeof(LoggingBehavior<,>))` at runtime. MDator uses `[assembly: OpenBehavior(typeof(LoggingBehavior<,>), Order = 0)]` at compile time. The attribute approach lets the source generator fuse behaviors directly into each pipeline at build time, eliminating runtime `MakeGenericType` calls.

### 2. Compile-time switch vs reflection

MediatR resolves handlers from DI using `MakeGenericType` and a wrapper cache at runtime. MDator emits a C# `switch` statement over the request type, dispatching directly to a strongly-typed `SendCore_*` method. Unknown request types fall through to a runtime DI-based fallback.

### 3. ModuleInitializer vs assembly scanning

MediatR scans assemblies at startup using reflection. MDator emits a `[ModuleInitializer]` in each assembly that contains handlers. The CLR runs these initializers at assembly load time, populating `MDatorGeneratedHook.Registrations` before `AddMDator()` is called. No reflection-based scanning occurs.

### 4. FuseOnly mode has no MediatR equivalent

MDator's `cfg.FuseOnly = true` suppresses runtime behavior enumeration entirely. Every behavior in the pipeline must be declared via `[assembly: OpenBehavior]`. This eliminates the `GetServices<IPipelineBehavior<,>>()` call per request. MediatR has no equivalent option.

### 5. No non-generic Send(IRequest) overload

MediatR v12 provides `Send(IRequest request)` which returns `Task`. MDator does not have this exact overload. Instead, use the object-typed dispatch:

```csharp
// MDator: use Send(object)
object? result = await mediator.Send((object)myRequest);
```

This uses a runtime type switch to route to the correct `SendCore_*` method or the DI fallback path.

## Known Migration Issues

### Cross-assembly dispatch

Multi-assembly setups work automatically. Each handler library's generator emits `[assembly: KnownRequest(typeof(...))]` attributes, and the host project's generator reads these to include all cross-assembly request types in its compile-time switch. Ensure handler libraries reference the full `MDator` package (not just `MDator.Abstractions`) so the generator runs. See [Cross-Assembly Scenarios](Cross-Assembly-Scenarios) for details.

### Open generic handlers

MediatR v12's `RegisterGenericHandlers = true` enables runtime registration of open generic handlers. In MDator, the source generator discovers open generic handler classes but intentionally excludes them from the compile-time switch (they cannot appear in a `switch` on concrete types). Open generic handlers are registered in DI and resolved through the runtime fallback path.

See [Known Limitations](Known-Limitations) for the full list of current constraints.

---
**Previous:** [Notification Publishers](Notification-Publishers) | **Next:** [How It Works](How-It-Works)
