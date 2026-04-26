# API Reference

Complete type reference for the MDator library. All types are in the `MDator` namespace unless otherwise noted.

## Core Dispatch

### `IMediator`

```csharp
public interface IMediator : ISender, IPublisher;
```

Union of `ISender` and `IPublisher`. Inject this when your code needs both request/response and pub/sub capabilities, or inject one of the narrower interfaces to restrict to a single responsibility.

### `ISender`

```csharp
public interface ISender
{
    Task<TResponse> Send<TResponse>(IRequest<TResponse> request, CancellationToken cancellationToken = default);
    Task Send<TRequest>(TRequest request, CancellationToken cancellationToken = default) where TRequest : IRequest;
    Task<object?> Send(object request, CancellationToken cancellationToken = default);
    IAsyncEnumerable<TResponse> CreateStream<TResponse>(IStreamRequest<TResponse> request, CancellationToken cancellationToken = default);
    IAsyncEnumerable<object?> CreateStream(object request, CancellationToken cancellationToken = default);
}
```

Sends a request to a single handler. The generic overloads dispatch via the generated compile-time switch for best performance. The `object` overloads use a runtime type check and are slower -- prefer the generic variants where possible. See [Requests & Handlers](Requests-and-Handlers) and [Streaming](Streaming).

### `IPublisher`

```csharp
public interface IPublisher
{
    Task Publish(object notification, CancellationToken cancellationToken = default);
    Task Publish<TNotification>(TNotification notification, CancellationToken cancellationToken = default)
        where TNotification : INotification;
}
```

Publishes a notification to zero or more handlers. The active `INotificationPublisher` strategy decides whether handlers run sequentially or concurrently. See [Notifications](Notifications) and [Notification Publishers](Notification-Publishers).

---

## Request Markers

### `IBaseRequest`

```csharp
public interface IBaseRequest;
```

Marker interface that both `IRequest` and `IRequest<TResponse>` extend. Allows accepting any request type in a single non-generic parameter slot.

### `IRequest`

```csharp
public interface IRequest : IBaseRequest;
```

Marks a request that does not return a value. Handled by `IRequestHandler<TRequest>`. See [Requests & Handlers](Requests-and-Handlers).

### `IRequest<out TResponse>`

```csharp
public interface IRequest<out TResponse> : IBaseRequest;
```

Marks a request that returns a `TResponse`. Handled by `IRequestHandler<TRequest, TResponse>`. See [Requests & Handlers](Requests-and-Handlers).

### `IStreamRequest<out TResponse>`

```csharp
public interface IStreamRequest<out TResponse>;
```

Marks a request whose handler produces an asynchronous stream of `TResponse` values. See [Streaming](Streaming).

---

## Handlers

### `IRequestHandler<in TRequest, TResponse>`

```csharp
public interface IRequestHandler<in TRequest, TResponse>
    where TRequest : IRequest<TResponse>
{
    Task<TResponse> Handle(TRequest request, CancellationToken cancellationToken);
}
```

Handles a request that returns a response. Exactly one handler must exist per request type. See [Requests & Handlers](Requests-and-Handlers).

### `IRequestHandler<in TRequest>`

```csharp
public interface IRequestHandler<in TRequest>
    where TRequest : IRequest
{
    Task Handle(TRequest request, CancellationToken cancellationToken);
}
```

Handles a request with no response (void). See [Requests & Handlers](Requests-and-Handlers).

### `IStreamRequestHandler<in TRequest, out TResponse>`

```csharp
public interface IStreamRequestHandler<in TRequest, out TResponse>
    where TRequest : IStreamRequest<TResponse>
{
    IAsyncEnumerable<TResponse> Handle(TRequest request, CancellationToken cancellationToken);
}
```

Handles a streaming request, producing an `IAsyncEnumerable<TResponse>`. See [Streaming](Streaming).

### `INotificationHandler<in TNotification>`

```csharp
public interface INotificationHandler<in TNotification>
    where TNotification : INotification
{
    Task Handle(TNotification notification, CancellationToken cancellationToken);
}
```

Handles a single notification. Multiple handlers may exist for the same notification type; the active `INotificationPublisher` decides how they are invoked. See [Notifications](Notifications).

---

## Pipeline

### `IPipelineBehavior<in TRequest, TResponse>`

```csharp
public delegate Task<TResponse> RequestHandlerDelegate<TResponse>();

public interface IPipelineBehavior<in TRequest, TResponse>
    where TRequest : notnull
{
    Task<TResponse> Handle(
        TRequest request,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken cancellationToken);
}
```

Wraps a request handler, enabling cross-cutting concerns (logging, validation, caching, transactions). Call `next()` to advance to the next behavior in the pipeline, or the handler itself. See [Pipeline Behaviors](Pipeline-Behaviors).

### `IStreamPipelineBehavior<in TRequest, TResponse>`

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

Wraps a stream request handler for cross-cutting concerns. See [Pipeline Behaviors](Pipeline-Behaviors) and [Streaming](Streaming).

### `IRequestPreProcessor<in TRequest>`

```csharp
public interface IRequestPreProcessor<in TRequest>
{
    Task Process(TRequest request, CancellationToken cancellationToken);
}
```

Runs before the request handler, inside the innermost pipeline scope. See [Pre/Post Processors](Pre-Post-Processors).

### `IRequestPostProcessor<in TRequest, in TResponse>`

```csharp
public interface IRequestPostProcessor<in TRequest, in TResponse>
{
    Task Process(TRequest request, TResponse response, CancellationToken cancellationToken);
}
```

Runs after the request handler has produced a response, only if the handler completed successfully. See [Pre/Post Processors](Pre-Post-Processors).

---

## Exception Handling

### `IRequestExceptionHandler<in TRequest, TResponse, in TException>`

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

Catches an exception thrown by a handler or downstream behavior and may convert it into a synthesized response by calling `state.SetHandled(response)`. Handlers are ordered by exception type specificity (most-derived first). See [Exception Handling](Exception-Handling).

### `IRequestExceptionAction<in TRequest, in TException>`

```csharp
public interface IRequestExceptionAction<in TRequest, in TException>
    where TRequest : notnull
    where TException : Exception
{
    Task Execute(TRequest request, TException exception, CancellationToken cancellationToken);
}
```

Observes an exception without being able to convert it into a response. Typically used for logging. Always runs even if an `IRequestExceptionHandler` marks the exception as handled. See [Exception Handling](Exception-Handling).

### `RequestExceptionHandlerState<TResponse>`

```csharp
public sealed class RequestExceptionHandlerState<TResponse>
{
    public bool Handled { get; }
    public TResponse? Response { get; }
    public void SetHandled(TResponse response);
}
```

Mutable state passed to exception handlers. Call `SetHandled` to swallow the exception and provide a replacement response. See [Exception Handling](Exception-Handling).

---

## Notification Infrastructure

### `INotificationPublisher`

```csharp
public interface INotificationPublisher
{
    Task Publish(
        IReadOnlyList<NotificationHandlerExecutor> handlerExecutors,
        INotification notification,
        CancellationToken cancellationToken);
}
```

Strategy for dispatching a notification to its handlers. Swap between sequential, parallel-wait, and parallel-fire semantics without touching handler code. See [Notification Publishers](Notification-Publishers).

### `NotificationHandlerExecutor`

```csharp
public readonly struct NotificationHandlerExecutor(
    object handlerInstance,
    Func<INotification, CancellationToken, Task> callback)
{
    public object HandlerInstance { get; }
    public Func<INotification, CancellationToken, Task> HandlerCallback { get; }
}
```

A single pending invocation of a notification handler: the handler instance plus the callback. Passed to `INotificationPublisher` so the publisher strategy can decide scheduling. See [Notification Publishers](Notification-Publishers).

---

## Types

### `Unit`

```csharp
public readonly struct Unit : IEquatable<Unit>, IComparable<Unit>, IComparable
{
    public static readonly Unit Value;
    public static readonly Task<Unit> Task;
}
```

Represents a "no-value" return. Used internally so void request handlers can slot into the generic `IRequest<TResponse>` / `IPipelineBehavior<TRequest, TResponse>` machinery uniformly. Handlers can return `Unit.Task` without allocating. See [Requests & Handlers](Requests-and-Handlers).

### `MDatorConfiguration`

```csharp
public sealed class MDatorConfiguration
{
    // --- Runtime settings ---
    public ServiceLifetime Lifetime { get; set; }                      // Default: Transient
    public bool FuseOnly { get; set; }                                 // Default: false
    public INotificationPublisher NotificationPublisher { get; set; }  // Default: ForEachAwaitPublisher
    public bool RegisterGenericHandlers { get; set; }                  // Source-compat marker

    // --- Runtime behavior registration ---
    public List<(Type ServiceType, Type ImplementationType, ServiceLifetime Lifetime)> AdditionalBehaviors { get; }
    public MDatorConfiguration AddBehavior<TImplementation>(ServiceLifetime lifetime = ServiceLifetime.Transient);
    public MDatorConfiguration AddBehavior(Type serviceType, Type implementationType, ServiceLifetime lifetime = ServiceLifetime.Transient);

    // --- Source-compat markers (no-ops at runtime) ---
    public MDatorConfiguration RegisterServicesFromAssemblyContaining<T>();
    public MDatorConfiguration RegisterServicesFromAssembly(Assembly assembly);
    public MDatorConfiguration RegisterServicesFromAssemblies(params Assembly[] assemblies);
}
```

Runtime configuration passed to `AddMDator(cfg => ...)`. The source generator handles handler and open-behavior discovery at compile time; this object controls runtime-only settings: default service lifetime, notification publisher strategy, `FuseOnly` mode, and dynamically-added closed behaviors. See [Configuration Reference](Configuration-Reference).

**Key properties:**

| Property | Default | Description |
|---|---|---|
| `Lifetime` | `Transient` | Default service lifetime for handlers, pre/post processors, and closed behaviors. |
| `FuseOnly` | `false` | When `true`, generated pipelines skip the per-request `GetServices<IPipelineBehavior<,>>()` enumeration and only use compile-time-declared behaviors. Eliminates the DI enumeration allocation. |
| `NotificationPublisher` | `ForEachAwaitPublisher` | Strategy for dispatching notifications to handlers. |
| `RegisterGenericHandlers` | `false` | Source-compat marker for MediatR migration. Open generic handlers are discovered automatically. |

### `ForEachAwaitPublisher`

```csharp
public sealed class ForEachAwaitPublisher : INotificationPublisher
```

Invokes handlers sequentially, awaiting each before starting the next. The first exception propagates immediately and remaining handlers are not run. This is the default publisher, matching MediatR's default behavior. See [Notification Publishers](Notification-Publishers).

### `TaskWhenAllPublisher`

```csharp
public sealed class TaskWhenAllPublisher : INotificationPublisher
```

Invokes all handlers concurrently via `Task.WhenAll`. Exceptions from all handlers are aggregated into an `AggregateException`. See [Notification Publishers](Notification-Publishers).

### `TaskWhenAllContinuationPublisher`

```csharp
public sealed class TaskWhenAllContinuationPublisher : INotificationPublisher
```

Starts every handler via `Task.Run` (scheduling them on the thread pool), then waits for all with `Task.WhenAll`. Handlers race until their first await point. See [Notification Publishers](Notification-Publishers).

---

## Attributes

### `OpenBehaviorAttribute`

```csharp
[AttributeUsage(AttributeTargets.Assembly, AllowMultiple = true, Inherited = false)]
public sealed class OpenBehaviorAttribute(Type behaviorType) : Attribute
{
    public Type BehaviorType { get; }
    public int Order { get; set; }  // Default: 0
}
```

Declares an open-generic pipeline behavior to be fused into every request pipeline by the source generator. This is the compile-time equivalent of MediatR's `cfg.AddOpenBehavior(typeof(...))`. Lower `Order` values run outermost (closer to the caller). See [Pipeline Behaviors](Pipeline-Behaviors).

### `KnownRequestAttribute`

```csharp
[AttributeUsage(AttributeTargets.Assembly, AllowMultiple = true, Inherited = false)]
public sealed class KnownRequestAttribute(Type requestType) : Attribute
{
    public Type RequestType { get; }
}
```

Adds a specific closed request type to the compile-time dispatcher. Use this for requests whose closed generic form is not syntactically referenced anywhere in the consuming assembly. Without this attribute, such requests fall through to the DI runtime fallback path. See [Cross-Assembly Scenarios](Cross-Assembly-Scenarios).

---

## Delegates

### `RequestHandlerDelegate<TResponse>`

```csharp
public delegate Task<TResponse> RequestHandlerDelegate<TResponse>();
```

Represents the next step in a request pipeline. Calling it advances to the next behavior or the request handler itself. Used as the `next` parameter in `IPipelineBehavior<TRequest, TResponse>.Handle`.

### `StreamHandlerDelegate<TResponse>`

```csharp
public delegate IAsyncEnumerable<TResponse> StreamHandlerDelegate<TResponse>();
```

Represents the next step in a stream request pipeline. Used as the `next` parameter in `IStreamPipelineBehavior<TRequest, TResponse>.Handle`.

---

## Extension Methods

### `MDatorServiceCollectionExtensions.AddMDator`

```csharp
public static IServiceCollection AddMDator(
    this IServiceCollection services,
    Action<MDatorConfiguration>? configure = null);
```

Entry point for registering MDator in an `IServiceCollection`. Runs all generated registration callbacks accumulated by module initializers, registers additional behaviors from `MDatorConfiguration.AdditionalBehaviors`, and registers the configuration and notification publisher as singletons. Throws `InvalidOperationException` if no generated registration callbacks were found. See [Installation](Installation) and [Quick Start](Quick-Start).

---

## Notification Marker

### `INotification`

```csharp
public interface INotification;
```

Marker interface for a notification broadcast to many handlers via `IPublisher.Publish`. See [Notifications](Notifications).

---

## Internal / Generated (EditorBrowsable.Never)

The following types are part of the runtime infrastructure used by MDator's generated code. They are marked `[EditorBrowsable(EditorBrowsableState.Never)]` and should not be depended on directly:

- **`MDatorGeneratedHook`** -- Static class holding a list of `Action<IServiceCollection, MDatorConfiguration>` registration callbacks. Populated by module initializers in each assembly that contains handlers.
- **`RuntimeDispatch`** -- Static class providing DI-based runtime dispatch for request and notification types not known at compile time. Exposes `SendFallback`, `SendVoidFallback`, `SendObjectFallback`, `StreamFallback`, `StreamObjectFallback`, and `PublishFallback`. Each entry point caches a compiled, strongly-typed delegate per runtime type so the warm path matches the compile-time switch in cost.
- **`GeneratedMediator`** -- The source-generator-emitted class (one per assembly) that implements `IMediator` with compile-time type switches. Contains the fast path for same-assembly requests.

These types may change between versions without notice. See [How It Works](How-It-Works) and [Generated Code Walkthrough](Generated-Code-Walkthrough) for an explanation of the generated code architecture.

---

**Previous:** [Cross-Assembly Scenarios](Cross-Assembly-Scenarios) | **Next:** [Samples Walkthrough](Samples-Walkthrough)
