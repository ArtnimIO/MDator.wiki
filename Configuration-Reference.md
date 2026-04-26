# Configuration Reference

## The AddMDator Entry Point

All MDator configuration flows through a single extension method on `IServiceCollection`:

```csharp
public static IServiceCollection AddMDator(
    this IServiceCollection services,
    Action<MDatorConfiguration>? configure = null)
```

The `configure` parameter is optional. Calling `services.AddMDator()` with no arguments uses all defaults.

When `AddMDator` executes, it:

1. Creates a new `MDatorConfiguration` with default values.
2. Invokes the user's `configure` callback (if provided).
3. Iterates every callback in `MDatorGeneratedHook.Registrations` -- these were placed there by `[ModuleInitializer]` methods emitted by the source generator in each assembly that contains handlers.
4. Registers any `AdditionalBehaviors` the user added via `AddBehavior`.
5. Registers the `MDatorConfiguration` instance as a singleton.
6. Registers the `NotificationPublisher` instance as a singleton.

If `MDatorGeneratedHook.Registrations` is empty (no assembly ran a module initializer), `AddMDator` throws `InvalidOperationException` with a diagnostic message asking you to verify that at least one project with handlers references the MDator package.

**Source:** `src/MDator/MDatorServiceCollectionExtensions.cs`

## MDatorConfiguration Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `Lifetime` | `ServiceLifetime` | `Transient` | Default lifetime for handlers, pre/post processors, and closed behaviors registered by the generator. Matches MediatR's default. |
| `FuseOnly` | `bool` | `false` | When `true`, generated pipelines only execute behaviors declared via `[assembly: OpenBehavior]` and closed behaviors referenced by type. The per-request `GetServices<IPipelineBehavior<,>>()` enumeration is skipped, eliminating its allocation. Runtime-added behaviors are ignored. |
| `NotificationPublisher` | `INotificationPublisher` | `new ForEachAwaitPublisher()` | Publisher strategy used by `IPublisher.Publish`. See [Notification Publishers](Notification-Publishers) for the three built-in options. |
| `RegisterGenericHandlers` | `bool` | `false` | Source-compatibility marker for MediatR v12 migration. Has no effect at runtime -- the source generator discovers open generic handlers automatically. |

**Source:** `src/MDator/MDatorConfiguration.cs`

## MDatorConfiguration Methods

### AddBehavior&lt;TImplementation&gt;(ServiceLifetime)

Registers a closed pipeline behavior at runtime. Use this for behaviors that live in an assembly the generator did not scan, or that you want to enable conditionally.

```csharp
cfg.AddBehavior<MyCacheBehavior>(ServiceLifetime.Scoped);
```

The behavior is added to the `AdditionalBehaviors` list and registered after all generated registrations complete.

### AddBehavior(Type serviceType, Type implementationType, ServiceLifetime)

Registers a closed behavior at runtime against a specific service type. Useful when the DI registration type differs from the implementation type.

```csharp
cfg.AddBehavior(
    typeof(IPipelineBehavior<GetUser, User>),
    typeof(GetUserCacheBehavior),
    ServiceLifetime.Scoped);
```

### RegisterServicesFromAssemblyContaining&lt;T&gt;(), RegisterServicesFromAssembly(Assembly), RegisterServicesFromAssemblies(params Assembly[])

These three methods are MediatR source-compatibility shims. They return `this` and do nothing -- the source generator scans the consuming compilation directly, so handler discovery is automatic. The shims exist so MediatR config code keeps compiling during migration.

The analyzer **`MDATOR0001`** flags every call at `Info` severity so migrators can find and remove them. The analyzer is `Info`-level (not `Warning`) so it never breaks `TreatWarningsAsErrors` builds.

```csharp
// All three are no-ops. MDATOR0001 flags each call.
cfg.RegisterServicesFromAssemblyContaining<Program>();
cfg.RegisterServicesFromAssembly(typeof(Program).Assembly);
cfg.RegisterServicesFromAssemblies(typeof(Program).Assembly, typeof(MyHandler).Assembly);
```

The recommended replacement is to drop the configure callback when it has no other content:

```csharp
services.AddMDator();
```

## Internal Properties (EditorBrowsable.Never)

These properties are hidden from IntelliSense and are populated by generated code. Do not set them manually.

### OpenBehaviorTypes

```csharp
[EditorBrowsable(EditorBrowsableState.Never)]
public List<(Type Type, int Order)> OpenBehaviorTypes { get; }
```

Populated by the source generator's `[ModuleInitializer]` registration code. Each `[assembly: OpenBehavior]` declaration results in a call to `cfg.RegisterOpenBehavior(type, order)`, which appends to this list. Used by `RuntimeDispatch` to chain open behaviors in the DI fallback path for cross-assembly handler dispatch.

### RegisterOpenBehavior(Type, int)

```csharp
[EditorBrowsable(EditorBrowsableState.Never)]
public void RegisterOpenBehavior(Type type, int order)
```

Called from generated registration code. Records an open behavior type so the runtime fallback path can resolve it. Deduplicates by type -- if the same type is already registered, the call is silently ignored.

## The Registration Pipeline

When you call `services.AddMDator(cfg => { ... })`, the following steps execute in order:

1. **Config created with defaults** -- A new `MDatorConfiguration` is constructed with `Lifetime = Transient`, `FuseOnly = false`, `NotificationPublisher = new ForEachAwaitPublisher()`.

2. **User callback runs** -- Your `configure` lambda executes, modifying the configuration object.

3. **Each generated registration callback runs** -- `MDatorGeneratedHook.Registrations` contains one callback per assembly that has MDator handlers. Each callback was added by a `[ModuleInitializer]` at assembly load time. The callbacks register:
   - `IMediator` / `ISender` / `IPublisher` (via `TryAdd` to avoid duplicates)
   - All discovered handlers under their concrete type and framework interface
   - Notification handlers (via `Add`, allowing multiple per notification type)
   - Pre/post processors, exception handlers, and exception actions
   - Closed behaviors under the `IPipelineBehavior<,>` interface
   - Open behaviors under their own open-generic type, plus a `cfg.RegisterOpenBehavior()` call

4. **AdditionalBehaviors registered** -- Behaviors added via `cfg.AddBehavior<T>()` are registered in DI.

5. **Config and publisher registered as singletons** -- `MDatorConfiguration` and `INotificationPublisher` are each registered as singletons so the generated mediator can resolve them.

## Service Lifetime Considerations

The `Lifetime` property controls the DI lifetime for all handler registrations emitted by the generator.

### Transient (default)

Each request creates a new handler instance. This matches MediatR's default behavior and is the safest choice. Handlers can hold non-thread-safe state without issues.

### Scoped

One handler instance per DI scope. Common for ASP.NET Core web applications where you want handlers to share scoped services (like `DbContext`) within a single HTTP request. Set this in your `Program.cs`:

```csharp
services.AddMDator(cfg => cfg.Lifetime = ServiceLifetime.Scoped);
```

### Singleton

One handler instance for the application's lifetime. Only use this when handlers are stateless or fully thread-safe. Singleton handlers must not depend on scoped services.

```csharp
services.AddMDator(cfg => cfg.Lifetime = ServiceLifetime.Singleton);
```

## Full Configuration Example

```csharp
using MDator;
using Microsoft.Extensions.DependencyInjection;

services.AddMDator(cfg =>
{
    // Use scoped lifetime for web scenarios (one handler per HTTP request)
    cfg.Lifetime = ServiceLifetime.Scoped;

    // Use parallel notification dispatch with error aggregation
    cfg.NotificationPublisher = new TaskWhenAllPublisher();

    // Suppress runtime behavior enumeration for pure compile-time pipelines
    cfg.FuseOnly = true;

    // Add a closed behavior at runtime (e.g. from an unscanned assembly)
    cfg.AddBehavior<MyTenantFilterBehavior>(ServiceLifetime.Scoped);

    // Add a behavior with explicit service type
    cfg.AddBehavior(
        typeof(IPipelineBehavior<GetUser, User>),
        typeof(GetUserCacheBehavior),
        ServiceLifetime.Scoped);
});
```

> The `RegisterServicesFromAssembly*` shims and `RegisterGenericHandlers` are
> intentionally omitted from this example -- they are MediatR source-compat
> no-ops. The `MDATOR0001` analyzer flags the method shims so migrators can
> remove them.

---
**Previous:** [Exception Handling](Exception-Handling) | **Next:** [Notification Publishers](Notification-Publishers)
