# How It Works

## Architecture Overview

MDator's core is a Roslyn **incremental source generator** (`IIncrementalGenerator`) that runs inside the C# compiler at build time. It inspects the source code of every assembly that references MDator, discovers all handler and behavior types, and emits a single `.g.cs` file containing a strongly-typed `IMediator` implementation with zero-reflection dispatch.

The generator is implemented in `MDator.SourceGenerator` (targeting `netstandard2.0` so it runs in all Roslyn host environments). It ships inside the MDator NuGet package under `analyzers/dotnet/cs`.

**Entry point:** `src/MDator.SourceGenerator/MDatorIncrementalGenerator.cs`

## The Three Phases

The generator follows a three-phase pipeline:

```
Discovery  -->  Model  -->  Emission
(Roslyn symbols)  (value-equatable records)  (C# source text)
```

1. **Discovery** -- Roslyn syntax and semantic providers identify handler classes, closed behaviors, open behavior attributes, and cross-assembly request types (via `[assembly: KnownRequest]` on referenced assemblies).
2. **Model** -- Discovered information is flattened into value-equatable records (`HandlerInfo`, `BehaviorInfo`, `CrossAssemblyRequestInfo`, `PipelineModel`) that enable Roslyn's incremental caching.
3. **Emission** -- `MediatorEmitter` transforms the model into the generated C# file.

## Phase 1: Discovery

### Handler Discovery

`HandlerDiscovery.Classify` examines each non-abstract class symbol and checks its `AllInterfaces` collection for the 8 MDator handler/processor interfaces. For each match, it produces a `HandlerInfo` record.

The method handles classes that implement multiple interfaces -- a single class implementing both `IRequestPreProcessor<T>` and `IRequestPostProcessor<T, TResponse>` yields two separate `HandlerInfo` records.

Two depth values are computed during discovery:

- **MessageTypeDepth** -- The inheritance depth of the request/notification type (how many base classes above `object`). Used at emit time to sort `switch` cases so that derived request types appear before their base types, preventing CS8120 (unreachable switch case) errors.
- **ExceptionDepth** -- The inheritance depth of the exception type parameter. Used to order exception handler catch blocks from most-specific to most-general.

Open generic handler classes (e.g., `RevertEntityCommandHandler<TEntity>`) are detected via `type.IsGenericType && type.TypeParameters.Length > 0`. They are included in the `HandlerInfo` list with `HandlerIsOpenGeneric = true` but are later filtered out of the compile-time switch (they cannot participate in pattern matching on concrete types).

**Source:** `src/MDator.SourceGenerator/Discovery/HandlerDiscovery.cs`

### Behavior Discovery

Behaviors are discovered through two paths:

**Closed behaviors** -- `BehaviorDiscovery.ClassifyClosed` finds non-abstract, non-open-generic classes that implement `IPipelineBehavior<TRequest, TResponse>` or `IStreamPipelineBehavior<TRequest, TResponse>`. These are registered in DI under the framework interface and resolved at runtime via `GetServices<IPipelineBehavior<,>>()`. Open-generic classes are explicitly skipped to avoid double registration with the attribute path.

**Open behaviors** -- `MDatorIncrementalGenerator.ExtractOpenBehaviors` reads `[assembly: OpenBehavior(typeof(...))]` attributes from the compilation's assembly-level attributes. For each attribute, it extracts the behavior type and `Order` value, then determines the `BehaviorKind` (Request or Stream) by checking if the type implements `IStreamPipelineBehavior<,>`.

**Cross-assembly requests** -- `MDatorIncrementalGenerator.ExtractCrossAssemblyRequests` reads `[assembly: KnownRequest(typeof(...))]` attributes from directly referenced assemblies via `compilation.SourceModule.ReferencedAssemblySymbols`. For each attribute, it resolves the request type symbol, classifies it by inspecting its interfaces (`IRequest<T>`, `IRequest`, `IStreamRequest<T>`, `INotification`), and produces a `CrossAssemblyRequestInfo` record. Types already handled by same-assembly handlers are deduplicated during emission.

**Source:** `src/MDator.SourceGenerator/Discovery/BehaviorDiscovery.cs`

### The HandlerKind Enum

The generator classifies every discovered handler into one of 8 kinds:

| HandlerKind | Interface | Description |
|---|---|---|
| `RequestWithResponse` | `IRequestHandler<TRequest, TResponse>` | Standard request/response handler |
| `RequestVoid` | `IRequestHandler<TRequest>` | Void request handler (no response value) |
| `Notification` | `INotificationHandler<TNotification>` | Notification handler (fan-out) |
| `Stream` | `IStreamRequestHandler<TRequest, TResponse>` | Streaming handler returning `IAsyncEnumerable<T>` |
| `PreProcessor` | `IRequestPreProcessor<TRequest>` | Runs before the handler |
| `PostProcessor` | `IRequestPostProcessor<TRequest, TResponse>` | Runs after a successful handler response |
| `ExceptionHandler` | `IRequestExceptionHandler<TRequest, TResponse, TException>` | Can convert an exception into a response |
| `ExceptionAction` | `IRequestExceptionAction<TRequest, TException>` | Observes exceptions (e.g., logging) without handling them |

**Source:** `src/MDator.SourceGenerator/Model/HandlerInfo.cs`

## Phase 2: Model

### PipelineModel

The top-level model record that feeds the emitter:

```csharp
internal sealed record PipelineModel(
    string RootNamespace,
    EquatableArray<HandlerInfo> Handlers,
    EquatableArray<BehaviorInfo> Behaviors,
    EquatableArray<CrossAssemblyRequestInfo> CrossAssemblyRequests);
```

- `RootNamespace` -- The consuming assembly's name. Used as the namespace for generated code (e.g., `MDator.Generated.MyApp`).
- `Handlers` -- All discovered handlers, pre/post processors, and exception handlers/actions.
- `Behaviors` -- All discovered behaviors (both closed from class scan and open from attributes).
- `CrossAssemblyRequests` -- Request/notification types discovered via `[assembly: KnownRequest]` on referenced assemblies.

The record is value-equatable so Roslyn's incremental pipeline can short-circuit emission when nothing relevant changed between compilations.

**Source:** `src/MDator.SourceGenerator/Model/PipelineModel.cs`

### TypeRef

A value-equatable reference to a type, capturing everything the emitter needs as strings and primitives:

```csharp
internal sealed record TypeRef(
    string GlobalName,    // e.g. "global::My.App.GetUserQuery"
    string SimpleName,    // e.g. "GetUserQuery"
    bool IsOpenGeneric,
    int TypeArity = 0);
```

Computed properties:

- `Identifier` -- Safe identifier derived from `SimpleName` (non-alphanumeric characters replaced with `_`). Used in generated method names like `SendCore_GetUserQuery`.
- `GlobalNameWithoutGenerics` -- The fully qualified name with any `<...>` suffix stripped. Used when the emitter needs to splice in its own type arguments.
- `GlobalNameUnbound` -- The unbound generic form for `typeof` expressions (e.g., `global::My.App.LoggingBehavior<,>`).

The generator never holds onto `INamedTypeSymbol` references past the transform step -- doing so would keep the entire compilation in memory and break incremental caching.

**Source:** `src/MDator.SourceGenerator/Model/TypeRef.cs`

### EquatableArray&lt;T&gt;

A lightweight immutable array wrapper that provides structural (value-based) equality:

```csharp
internal readonly struct EquatableArray<T> : IEquatable<EquatableArray<T>>, IEnumerable<T>
    where T : IEquatable<T>
```

Standard `ImmutableArray<T>` uses reference equality, which breaks Roslyn's incremental generator caching. `EquatableArray<T>` compares element-by-element, so the pipeline correctly short-circuits when the discovered set of handlers has not changed.

**Source:** `src/MDator.SourceGenerator/Model/EquatableArray.cs`

## Phase 3: Emission

### MediatorEmitter

The emitter receives a `PipelineModel` and produces the entire generated source file as a string. It groups handlers by kind into dictionaries for efficient lookup, then emits two classes:

1. **MDatorGeneratedRegistration** -- DI registration code with a `[ModuleInitializer]`.
2. **GeneratedMediator** -- The sealed `IMediator` implementation with compile-time dispatch.

The emitter sorts handlers by `MessageTypeDepth` (descending) before emitting `switch` cases, ensuring derived request types appear before their base types.

Open behaviors are sorted by `Order` (ascending), then by `GlobalName` for determinism when orders are equal.

**Source:** `src/MDator.SourceGenerator/Emit/MediatorEmitter.cs`

### CodeWriter

A minimal indented `StringBuilder` wrapper that produces readable generated code:

```csharp
internal sealed class CodeWriter
{
    public CodeWriter Line(string text = "");
    public CodeWriter OpenBrace();   // writes "{" and indents
    public CodeWriter CloseBrace();  // dedents and writes "}"
    public CodeWriter Indent();
    public CodeWriter Dedent();
}
```

The generator uses `CodeWriter` instead of Roslyn's `SyntaxFactory` to maintain tight control over whitespace and produce clean output that is easy to read when users inspect the generated file via "Go To Definition" in their IDE.

**Source:** `src/MDator.SourceGenerator/Emit/CodeWriter.cs`

## The Generated File Structure

The emitted `MDatorGenerated.g.cs` file has this structure:

```csharp
// <auto-generated />
#nullable enable
#pragma warning disable CS1591   // missing XML doc on generated members

using System;
using System.Collections.Generic;
using System.Runtime.CompilerServices;
using System.Threading;
using System.Threading.Tasks;
using Microsoft.Extensions.DependencyInjection;
using MDator;

[assembly: global::MDator.KnownRequestAttribute(typeof(global::MyApp.GetUser))]
[assembly: global::MDator.KnownRequestAttribute(typeof(global::MyApp.CreateOrder))]
// ... one per handler's request/notification type

namespace MDator.Generated.{AssemblyName}
{
    internal static class MDatorGeneratedRegistration
    {
        [ModuleInitializer]
        internal static void Init() { ... }

        private static void Register(IServiceCollection services, MDatorConfiguration cfg) { ... }
    }

    internal sealed class GeneratedMediator : IMediator
    {
        // Constructor, fields
        // Send<TResponse>(...) with switch
        // Send<TRequest>(...) for void requests
        // Send(object) with switch
        // CreateStream<TResponse>(...) with switch
        // CreateStream(object) with switch
        // Publish<TNotification>(...) with switch
        // Publish(object) with switch
        // SendCore_* methods (one per request type)
        // SendVoidCore_* methods
        // StreamCore_* methods
        // PublishCore_* methods
    }
}
```

The namespace includes the assembly name (sanitized to a valid identifier) to prevent collisions when multiple assemblies each generate their own mediator.

## Module Initializer Registration

The generated `MDatorGeneratedRegistration` class uses the `[ModuleInitializer]` attribute:

```csharp
[ModuleInitializer]
internal static void Init()
{
    MDatorGeneratedHook.Registrations.Add(Register);
}
```

The CLR runs `Init()` automatically when the assembly is loaded -- before any user code executes. This appends the assembly's registration callback to the static `MDatorGeneratedHook.Registrations` list.

When `AddMDator()` is called in the composition root, it drains all accumulated callbacks:

```csharp
foreach (var register in MDatorGeneratedHook.Registrations)
{
    register(services, cfg);
}
```

This design means:
- **No assembly scanning** -- The CLR handles discovery via module initializers.
- **Multi-assembly support** -- Each assembly that contains handlers contributes its own callback.
- **Ordering is deterministic** -- Callbacks run in the order assemblies were loaded by the CLR.
- **Zero startup reflection** -- No `Assembly.GetTypes()` or attribute scanning at runtime.

For a detailed look at what gets generated, see [Generated Code Walkthrough](Generated-Code-Walkthrough).

---
**Previous:** [MediatR Migration Guide](MediatR-Migration-Guide) | **Next:** [Generated Code Walkthrough](Generated-Code-Walkthrough)
