# Requests and Handlers

## Overview

Requests are the primary dispatch mechanism in MDator. Each request type maps to **exactly one handler** -- if you need fan-out to multiple handlers, use [Notifications](Notifications) instead.

MDator supports three kinds of requests:

| Kind | Request Interface | Handler Interface | Return |
|---|---|---|---|
| With response | `IRequest<TResponse>` | `IRequestHandler<TRequest, TResponse>` | `Task<TResponse>` |
| Void | `IRequest` | `IRequestHandler<TRequest>` | `Task` |
| Object-typed | Any `IBaseRequest` passed as `object` | Same handler, dispatched at runtime | `Task<object?>` |

All interface shapes are source-level identical to MediatR v12.

## Request with Response

Mark your request type with `IRequest<TResponse>` and implement a handler with the matching `IRequestHandler<TRequest, TResponse>` interface.

**Interface signatures:**

```csharp
public interface IRequest<out TResponse> : IBaseRequest;

public interface IRequestHandler<in TRequest, TResponse>
    where TRequest : IRequest<TResponse>
{
    Task<TResponse> Handle(TRequest request, CancellationToken cancellationToken);
}
```

**Complete example:**

```csharp
using MDator;

public record GetUser(int Id) : IRequest<User>;

public record User(int Id, string Name);

public sealed class GetUserHandler : IRequestHandler<GetUser, User>
{
    public Task<User> Handle(GetUser request, CancellationToken cancellationToken)
        => Task.FromResult(new User(request.Id, $"user-{request.Id}"));
}
```

**Usage:**

```csharp
var user = await mediator.Send(new GetUser(42));
// user.Name == "user-42"
```

At build time, the source generator emits a `SendCore_GetUser` method that resolves `GetUserHandler` from DI and calls it directly -- no reflection, no dictionary lookups.

## Void Requests

Requests that perform an action but return no value implement `IRequest` (without a generic parameter).

**Interface signatures:**

```csharp
public interface IRequest : IBaseRequest;

public interface IRequestHandler<in TRequest>
    where TRequest : IRequest
{
    Task Handle(TRequest request, CancellationToken cancellationToken);
}
```

**Example:**

```csharp
using MDator;

public record DeleteUser(int Id) : IRequest;

public sealed class DeleteUserHandler : IRequestHandler<DeleteUser>
{
    public Task Handle(DeleteUser request, CancellationToken cancellationToken)
    {
        // Perform deletion logic
        return Task.CompletedTask;
    }
}
```

**Usage:**

```csharp
await mediator.Send(new DeleteUser(42));
```

Internally, void handlers are modeled as `IRequestHandler<TRequest, Unit>` for pipeline uniformity. This means pipeline behaviors and pre/post processors work identically for void and response-bearing requests. Users never need to interact with `Unit` directly -- the generated code handles the adapter transparently.

## The Unit Type

`Unit` is a readonly struct representing "no value." It exists so that void requests can flow through the same generic pipeline infrastructure as response-bearing requests.

```csharp
public readonly struct Unit : IEquatable<Unit>, IComparable<Unit>, IComparable
{
    public static readonly Unit Value = default;
    public static readonly Task<Unit> Task = System.Threading.Tasks.Task.FromResult(Value);
}
```

Key members:

- `Unit.Value` -- the singleton instance.
- `Unit.Task` -- a cached completed `Task<Unit>` to avoid allocations.

You rarely need to use `Unit` directly. It is an implementation detail that keeps the pipeline generic machinery uniform.

## Object-Typed Dispatch

When the request type is not known at compile time, you can pass it as `object`:

```csharp
Task<object?> Send(object request, CancellationToken cancellationToken = default);
```

**Example:**

```csharp
object request = new GetUser(42);
object? result = await mediator.Send(request);
// result is a User instance, boxed as object
```

The generated code dispatches this via a runtime type switch over all known request types. Despite being a runtime type check, the generated code still contains no reflection and no `MakeGenericType` calls -- it is a compile-time-emitted `switch` statement with one case per known request type, falling back to a runtime dispatch helper for requests discovered in other assemblies.

Prefer the generic `Send<TResponse>` overload when the type is known statically. The object overload exists for framework scenarios (e.g., dispatching from a message bus where the type is deserialized dynamically).

## IBaseRequest

`IBaseRequest` is the non-generic base marker that both `IRequest` and `IRequest<TResponse>` implement:

```csharp
public interface IBaseRequest;
public interface IRequest : IBaseRequest;
public interface IRequest<out TResponse> : IBaseRequest;
```

This allows APIs that accept any request regardless of whether it has a response. You typically do not implement `IBaseRequest` directly -- use `IRequest` or `IRequest<TResponse>` instead.

## How Handlers Are Discovered

The MDator source generator is a Roslyn incremental source generator. It discovers handlers at compile time by:

1. **Syntax filtering** -- The generator looks at every `ClassDeclarationSyntax` node that has a base list (i.e., implements or inherits something).

2. **Semantic classification** -- For each candidate class, the generator inspects its implemented interfaces to check for MDator handler interfaces (`IRequestHandler<,>`, `IRequestHandler<>`, `INotificationHandler<>`, etc.).

3. **Filtering** -- Abstract classes are skipped. Open-generic handler classes (e.g., a base handler with unresolved type parameters) are filtered from the compile-time dispatch switch, since they cannot be instantiated directly.

4. **Code emission** -- Each discovered handler gets a dedicated `SendCore_*` method in the generated `GeneratedMediator` class, with a direct call to the concrete handler type.

Because discovery happens entirely at compile time, there is no startup assembly scanning cost and no runtime reflection.

## Type Hierarchy Ordering

When request types form an inheritance hierarchy, the generated type switch must check derived types before base types to avoid unreachable cases. MDator handles this automatically.

**Example:**

```csharp
public record GetEntity(int Id) : IRequest<Entity>;
public record GetUser(int Id) : GetEntity(Id); // inherits from GetEntity
```

The source generator computes an **inheritance depth** for each request type (counting the number of base types in its chain). The generated switch orders cases by descending depth, so `GetUser` (depth 2) appears before `GetEntity` (depth 1):

```csharp
// Generated code (simplified):
switch (request)
{
    case GetUser req:       return SendCore_GetUser(req, ct);
    case GetEntity req:     return SendCore_GetEntity(req, ct);
    default:                return SendUnknown<TResponse>(request, ct);
}
```

This ensures that `new GetUser(42)` is dispatched to `GetUserHandler`, not `GetEntityHandler`.

## Registering Handlers in DI

The source generator emits a `[ModuleInitializer]` that registers all discovered handlers with the DI container when `services.AddMDator()` is called. Each handler is registered under both its concrete type and its interface:

```csharp
// Generated registration (simplified):
services.Add(new ServiceDescriptor(typeof(GetUserHandler), typeof(GetUserHandler), lifetime));
services.Add(new ServiceDescriptor(typeof(IRequestHandler<GetUser, User>),
    sp => sp.GetRequiredService<GetUserHandler>(), lifetime));
```

The lifetime defaults to `ServiceLifetime.Transient` (matching MediatR's default) and can be changed via configuration:

```csharp
services.AddMDator(cfg =>
{
    cfg.Lifetime = ServiceLifetime.Scoped;
});
```

The dual registration (concrete + interface) allows the generated pipeline to resolve the handler by its concrete type for maximum performance, while still making the interface resolvable for testing or cross-assembly fallback scenarios.

---
**Previous:** [Quick Start](Quick-Start) | **Next:** [Notifications](Notifications)
