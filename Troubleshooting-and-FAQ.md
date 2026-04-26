# Troubleshooting & FAQ

## Common Errors

### "MDator: no generated registration callbacks were found"

**Full message:**
```
System.InvalidOperationException: MDator: no generated registration callbacks were found.
Make sure at least one project that declares MDator handlers references the MDator package
so the source generator runs, and that it actually contains at least one handler.
```

**When it occurs:** At startup when `AddMDator()` is called and `MDatorGeneratedHook.Registrations` is empty.

**Causes and fixes:**

1. **No handlers in the project.** The source generator only emits registration code when it discovers at least one handler (any type implementing `IRequestHandler<,>`, `IRequestHandler<>`, `IStreamRequestHandler<,>`, or `INotificationHandler<>`). Add at least one handler to your project.

2. **MDator package not referenced correctly.** The project containing your handlers must reference the `MDator` package (not just `MDator.Abstractions`). The `MDator` package includes the source generator that emits the registration code. If you only reference `MDator.Abstractions`, you get the interfaces but no generated code.

3. **Unsupported target framework.** The source generator requires a target framework compatible with .NET's source generator infrastructure. Ensure your project targets a supported TFM.

4. **Build not up to date.** Source generators run during compilation. If you added handlers but did not rebuild, the registration code has not been emitted yet. Run `dotnet build` to trigger the generator.

---

### "MDator: no handler known for request type '...'"

**Full message:**
```
System.InvalidOperationException: MDator: no handler known for request type
'MyNamespace.MyRequest'. The type does not implement IRequest or IRequest<TResponse>.
```

**When it occurs:** At runtime when `Send(object)` is called with an object that does not implement `IRequest` or `IRequest<TResponse>`.

**Fixes:**
1. Ensure your request type implements `IRequest` (for void requests) or `IRequest<TResponse>` (for requests with a response).
2. If using `Send(object)`, verify the runtime type of the object, not just the compile-time type.

---

## FAQ

### Can I use MDator in a class library?

Yes. Reference the `MDator` package (not just `MDator.Abstractions`) in the class library so the source generator runs and discovers handlers in that assembly. Your composition root (the application entry point) calls `AddMDator()` which picks up all registration callbacks from every assembly whose module initializer has run.

Each assembly that references `MDator` and contains handlers will have its own generated registration code that runs via a `[ModuleInitializer]`.

---

### Can I mix MDator and MediatR in the same project?

Technically yes, since they use different namespaces (`MDator` vs `MediatR`). However, this is not recommended because:

- Both register `IServiceProvider`-based pipelines that could conflict in DI.
- Handler interfaces have the same shapes but different namespaces, which can be confusing.
- The intent of MDator is to be a drop-in replacement, not a coexistence partner.

If you are migrating from MediatR, the recommended approach is to migrate one project at a time. See [MediatR Migration Guide](MediatR-Migration-Guide).

---

### Does MDator support keyed services?

Not yet. MDator registers all handlers and behaviors as standard (non-keyed) DI services. Keyed service support may be added in a future release.

---

### How do I see the generated code?

There are two ways:

**1. File system:** After building, look in your project's output directory:
```
obj/Debug/net9.0/generated/MDator.SourceGenerator/...
```
The exact path depends on your target framework. The generated file is typically named `MDatorGenerated.g.cs`.

**2. IDE navigation:** In Visual Studio or Rider, you can use "Go to Definition" (F12) on `IMediator` or on the `AddMDator` call to navigate to the generated implementation. You can also expand the "Analyzers" node in Solution Explorer to find the generated files.

---

### Why does MDator use assembly-level attributes for open behaviors?

Source generators run at compile time, before any runtime DI registration code executes. The generator cannot see fluent API calls like `cfg.AddOpenBehavior(typeof(...))` because those are runtime expressions. Assembly-level attributes are standard compile-time metadata that the generator can read directly from the Roslyn compilation model.

```csharp
[assembly: MDator.OpenBehavior(typeof(LoggingBehavior<,>), Order = 0)]
[assembly: MDator.OpenBehavior(typeof(ValidationBehavior<,>), Order = 1)]
```

This is the key architectural difference from MediatR: behaviors are declared statically so the generator can fuse them into each request's pipeline at compile time, eliminating the runtime `GetServices<IPipelineBehavior<,>>()` enumeration.

---

### Does FuseOnly improve performance?

Yes. When `cfg.FuseOnly = true`:

- The generated pipeline for each request type only includes behaviors declared via `[assembly: OpenBehavior(...)]` and closed behaviors referenced by type in the consuming assembly.
- The per-request `sp.GetServices<IPipelineBehavior<TRequest, TResponse>>()` DI enumeration is skipped entirely.
- This eliminates the allocation of the `IEnumerable<>` and the service resolution overhead for each request.

The trade-off is that any behaviors registered at runtime (via `cfg.AddBehavior(...)` or directly in DI) will be **ignored** when `FuseOnly` is enabled. Only use this when all your behaviors are statically declared.

---

### Can I write a custom INotificationPublisher?

Yes. Implement the `INotificationPublisher` interface and set it on the configuration:

```csharp
services.AddMDator(cfg =>
{
    cfg.NotificationPublisher = new MyCustomPublisher();
});
```

Your implementation receives a `IReadOnlyList<NotificationHandlerExecutor>` and decides how to schedule them. See [Notification Publishers](Notification-Publishers) for the built-in strategies and how to write your own.

---

### How does MDator handle CancellationToken?

`CancellationToken` is threaded through the entire pipeline:

1. The caller passes a `CancellationToken` to `Send`, `Publish`, or `CreateStream`.
2. Each pipeline behavior receives it and should pass it along when calling `next()` or any async operations.
3. Pre-processors, post-processors, and the handler itself all receive it.
4. Generated code uses `ConfigureAwait(false)` throughout to avoid capturing the synchronization context.

Always pass the `CancellationToken` through your behaviors and handlers. Do not ignore it -- the pipeline relies on cooperative cancellation.

---

### What happens if I forget to register a handler?

If no handler exists for a request type:

- **Compile-time switch:** The request falls through to the runtime fallback path, which calls `sp.GetRequiredService<IRequestHandler<TRequest, TResponse>>()`.
- **Runtime:** The DI container throws an `InvalidOperationException` indicating that no service of that type is registered.

MDator does not currently emit a compile-time diagnostic for missing handlers. This is planned for a future release. See [Known Limitations](Known-Limitations).

---

### How do I control the order of pipeline behaviors?

Open behaviors are ordered by their `Order` property on the `[OpenBehavior]` attribute. Lower values run outermost (closer to the caller):

```csharp
[assembly: MDator.OpenBehavior(typeof(LoggingBehavior<,>), Order = 0)]    // Outermost
[assembly: MDator.OpenBehavior(typeof(ValidationBehavior<,>), Order = 1)]  // Middle
[assembly: MDator.OpenBehavior(typeof(TransactionBehavior<,>), Order = 2)] // Innermost
```

Closed behaviors (targeting a specific request type) are discovered by the generator and run inside the open behavior chain. See [Pipeline Behaviors](Pipeline-Behaviors).

---

### What is the RegisterServicesFromAssemblyContaining method for?

`RegisterServicesFromAssemblyContaining<T>()`, `RegisterServicesFromAssembly(Assembly)`, and `RegisterServicesFromAssemblies(params Assembly[])` are source-compatibility shims for MediatR migration. They have **no effect** -- the source generator scans the consuming compilation directly, so handler discovery is automatic. The shims exist purely so MediatR config code keeps compiling during migration.

The analyzer **`MDATOR0001`** flags every call at `Info` severity so you can find and remove them. The recommended replacement is to drop the configure callback when it has no other content:

```csharp
// Before (MediatR migration carryover):
services.AddMDator(cfg =>
{
    cfg.RegisterServicesFromAssemblyContaining<Program>();  // MDATOR0001
});

// After:
services.AddMDator();
```

---

**Previous:** [Known Limitations](Known-Limitations)
