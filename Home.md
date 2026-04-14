# MDator

## What is MDator?

MDator is a source-generated, MediatR-compatible mediator library for .NET. It replaces MediatR's runtime reflection with a C# incremental source generator that discovers handlers, composes pipelines, and emits a strongly-typed `IMediator` implementation at compile time. The public API mirrors MediatR v12, so migrating is typically a namespace find-replace. MDator is MIT licensed.

## Why MDator over MediatR?

| | MediatR v12 | MDator |
|---|---|---|
| **Handler dispatch** | Reflection + `MakeGenericType` + wrapper cache | Compile-time `switch` per request type |
| **Pipeline composition** | Runtime closure chain, services resolved reflectively | Generated per-request pipeline, behaviors fused at compile time |
| **Open generic behaviors** | Closed at runtime via DI's open-generic support | Fused by the generator into each concrete pipeline |
| **Registration** | Assembly scanning at startup | Source-generated `[ModuleInitializer]`, zero startup cost |
| **License** | Commercial (v13+) | MIT |

## Key Features at a Glance

- **[Requests and Handlers](Requests-and-Handlers)** -- `IRequest<T>`, `IRequestHandler<,>`, and void requests, with the same API as MediatR v12
- **[Notifications](Notifications)** -- Fan-out to multiple `INotificationHandler<T>` implementations with configurable publisher strategies
- **[Pipeline Behaviors](Pipeline-Behaviors)** -- Open generic behaviors declared via `[assembly: OpenBehavior]` and fused into each pipeline at compile time
- **[Streaming](Streaming)** -- `IStreamRequest<T>` and `IAsyncEnumerable<T>`-based streaming with stream pipeline behaviors
- **[Pre/Post Processors](Pre-Post-Processors)** -- `IRequestPreProcessor<T>` and `IRequestPostProcessor<T, TResponse>` hooks around handlers
- **[Exception Handling](Exception-Handling)** -- `IRequestExceptionHandler<,,>` and `IRequestExceptionAction<,>` for structured error recovery
- **[Configuration Reference](Configuration-Reference)** -- `FuseOnly` mode, lifetime control, notification publisher selection, and runtime behavior registration
- **[MediatR Migration Guide](MediatR-Migration-Guide)** -- Step-by-step guide for switching from MediatR to MDator

## Getting Started

### 1. Install MDator

```xml
<PackageReference Include="MDator" Version="0.2.4" />
```

This single package brings in the runtime library, abstractions, and the source generator.

### 2. Define a Request and Handler

```csharp
using MDator;

public record Ping(string Message) : IRequest<string>;

public sealed class PingHandler : IRequestHandler<Ping, string>
{
    public Task<string> Handle(Ping request, CancellationToken ct)
        => Task.FromResult($"Pong: {request.Message}");
}
```

### 3. Register and Use MDator

```csharp
using MDator;
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();
services.AddMDator();
await using var sp = services.BuildServiceProvider();

var mediator = sp.GetRequiredService<IMediator>();
var result = await mediator.Send(new Ping("hello"));
Console.WriteLine(result); // Pong: hello
```

At build time, the source generator discovers `Ping` and `PingHandler`, emits a `GeneratedMediator` class with a direct dispatch path -- no reflection, no dictionary lookups.

## Project Structure

| Assembly | Target Framework | Purpose |
|---|---|---|
| `MDator.Abstractions` | netstandard2.0 | Interfaces (`IRequest<T>`, `IMediator`, etc.), `Unit`, and attributes. Reference this from handler libraries that don't need the generator. |
| `MDator` | net9.0, net10.0 | Runtime shell: `AddMDator()`, `MDatorConfiguration`, notification publishers. Bundles the source generator as an analyzer. |
| `MDator.SourceGenerator` | netstandard2.0 | Roslyn incremental source generator. Shipped inside the `MDator` NuGet package under `analyzers/dotnet/cs`. |

## Current Status

MDator is at **v0.2** and under active development. The core feature set -- requests, notifications, pipeline behaviors, streaming, pre/post processors, and exception handling -- is functional and tested. However, as a young project, there may be edge cases not yet covered and APIs may evolve before a 1.0 release.

See [Known Limitations](Known-Limitations) for a list of current constraints and planned improvements.

---
**Next:** [Installation](Installation)
