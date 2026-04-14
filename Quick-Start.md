# Quick Start

This page walks through building a minimal console application with MDator from scratch.

## 1. Create a New Project

```bash
dotnet new console -n MDatorQuickStart
cd MDatorQuickStart
dotnet add package MDator
dotnet add package Microsoft.Extensions.Hosting
```

The `MDator` package includes the runtime library, abstractions, and the source generator. The `Microsoft.Extensions.Hosting` package provides the generic host with built-in dependency injection.

## 2. Define a Request and Handler

Create a file called `Ping.cs`:

```csharp
using MDator;

public record Ping(string Message) : IRequest<string>;

public sealed class PingHandler : IRequestHandler<Ping, string>
{
    public Task<string> Handle(Ping request, CancellationToken ct)
        => Task.FromResult($"Pong: {request.Message}");
}
```

This is identical to MediatR's API. `Ping` is a request that carries a `Message` and expects a `string` response. `PingHandler` is the handler that processes it.

## 3. Register MDator

Replace the contents of `Program.cs` with:

```csharp
using MDator;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;

var builder = Host.CreateApplicationBuilder(args);

builder.Services.AddMDator();

using var host = builder.Build();

var mediator = host.Services.GetRequiredService<IMediator>();

var result = await mediator.Send(new Ping("hello"));
Console.WriteLine(result);
```

`AddMDator()` registers the generated mediator and all discovered handlers with the dependency injection container. No assembly scanning configuration is needed -- the source generator already knows which handlers exist at compile time.

## 4. Send a Request

Run the application:

```bash
dotnet run
```

Output:

```
Pong: hello
```

## What Just Happened?

Here is what MDator did at each stage:

**At compile time**, the source generator (`MDator.SourceGenerator`) scanned your project and found:

- `Ping` implements `IRequest<string>` -- it is a request type.
- `PingHandler` implements `IRequestHandler<Ping, string>` -- it is the handler for `Ping`.

The generator emitted a file called `MDatorGenerated.g.cs` (visible under `obj/Debug/net9.0/generated/`) containing:

1. **`MDatorGeneratedRegistration`** -- A static class with a `[ModuleInitializer]` method that registers `PingHandler` into the DI container. This runs automatically when the assembly loads, before `AddMDator()` is even called.

2. **`GeneratedMediator`** -- A sealed class implementing `IMediator` with a compile-time `switch` statement that routes `Ping` directly to a strongly-typed `SendCore_Ping` method. That method resolves `PingHandler` from the service provider and invokes it -- no reflection, no `MakeGenericType`, no dictionary lookups.

**At runtime**, when you called `mediator.Send(new Ping("hello"))`:

1. `GeneratedMediator.Send<string>()` matched `Ping` in its type switch.
2. `SendCore_Ping` resolved `PingHandler` from the `IServiceProvider`.
3. `PingHandler.Handle()` ran and returned `"Pong: hello"`.

The entire dispatch path is ordinary C# method calls -- the same code you would write by hand, but generated automatically.

## Next Steps

- **[Requests and Handlers](Requests-and-Handlers)** -- Void requests, object-typed dispatch, and handler patterns
- **[Notifications](Notifications)** -- Fan-out to multiple handlers with configurable publisher strategies
- **[Pipeline Behaviors](Pipeline-Behaviors)** -- Cross-cutting concerns like logging and validation via `[assembly: OpenBehavior]`
- **[Streaming](Streaming)** -- `IAsyncEnumerable<T>`-based streaming requests
- **[Pre/Post Processors](Pre-Post-Processors)** -- Run logic before and after handlers
- **[Exception Handling](Exception-Handling)** -- Structured error recovery with exception handlers and actions
- **[Configuration Reference](Configuration-Reference)** -- Lifetime, `FuseOnly` mode, notification publishers, and more
- **[MediatR Migration Guide](MediatR-Migration-Guide)** -- Step-by-step migration from MediatR to MDator

---
**Next:** [Requests and Handlers](Requests-and-Handlers) | **Previous:** [Installation](Installation)
