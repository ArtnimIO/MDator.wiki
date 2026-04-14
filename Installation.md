# Installation

## Package Reference

Add a single package reference to your project file:

```xml
<PackageReference Include="MDator" Version="0.2.4" />
```

This is the only package you need. It transitively brings in everything required: the abstractions, the runtime library, and the source generator.

## What Gets Installed

The `MDator` NuGet package contains three assemblies:

| Assembly | Role |
|---|---|
| **MDator.Abstractions** | Interfaces (`IRequest<T>`, `IMediator`, `IPipelineBehavior<,>`, etc.), the `Unit` type, and attributes like `[OpenBehavior]`. |
| **MDator** | Runtime library: the `AddMDator()` extension method, `MDatorConfiguration`, and notification publisher implementations (`ForEachAwaitPublisher`, `TaskWhenAllPublisher`, `TaskWhenAllContinuationPublisher`). |
| **MDator.SourceGenerator** | A Roslyn incremental source generator that runs at compile time. It is bundled inside the NuGet package under `analyzers/dotnet/cs` and activates automatically -- you never reference it directly. |

The generator is packaged as an **analyzer**, which is the standard mechanism for shipping Roslyn source generators via NuGet. Your IDE and `dotnet build` both pick it up without any extra configuration.

## Target Frameworks

| Assembly | Target Framework | Notes |
|---|---|---|
| `MDator.Abstractions` | netstandard2.0 | Can be referenced from any .NET platform (Framework 4.6.1+, .NET Core 2.0+, .NET 5+). |
| `MDator` | net9.0, net10.0 | The runtime library requires .NET 9 or later. |
| `MDator.SourceGenerator` | netstandard2.0 | Runs inside the Roslyn compiler process. The netstandard2.0 target ensures compatibility with all supported SDK versions. |

**Consumer projects must target net9.0 or later.** The runtime library (`MDator`) and the generated code both depend on APIs available in .NET 9+.

## Handler Library Projects

In solutions with multiple projects, you may want to define handlers in a separate class library and reference them from your composition root (e.g., a web API or console host).

Handler libraries should reference the `MDator` package -- not just `MDator.Abstractions` -- so that the source generator runs in that project and discovers the handlers declared there:

```xml
<!-- In your handler library .csproj -->
<PackageReference Include="MDator" Version="0.2.4" />
```

Each project that references `MDator` and contains handlers will get its own generated `MDatorGeneratedRegistration` class with a `[ModuleInitializer]`. When `AddMDator()` is called in the composition root, all module initializers from all referenced assemblies contribute their registrations automatically.

If a library only defines interfaces or DTOs (no handlers), referencing `MDator.Abstractions` alone is sufficient and avoids running the generator unnecessarily.

## Verifying the Generator is Active

After building your project, you can confirm the source generator ran by checking for the generated file:

```
obj/Debug/net9.0/generated/MDator.SourceGenerator/MDator.SourceGenerator.MDatorIncrementalGenerator/MDatorGenerated.g.cs
```

The exact path varies by configuration (`Debug`/`Release`) and target framework (`net9.0`/`net10.0`).

**IDE tip:** In Visual Studio or Rider, you can use **Go To Definition** (F12) on `AddMDator()` or on `GeneratedMediator` to navigate into the generated source. This is a quick way to inspect the dispatch switch, see which handlers were discovered, and verify that your pipeline behaviors are being fused correctly.

If the generated file is missing or empty, check that:

1. Your project targets net9.0 or later.
2. The `MDator` package reference is present (not just `MDator.Abstractions`).
3. At least one handler (`IRequestHandler<,>`, `INotificationHandler<>`, etc.) exists in the project.

---
**Next:** [Quick Start](Quick-Start) | **Previous:** [Home](Home)
