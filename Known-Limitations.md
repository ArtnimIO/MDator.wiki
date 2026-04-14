# Known Limitations

## Overview

MDator is functional for single-assembly projects and covers the full MediatR API surface (requests, notifications, pipeline behaviors, streaming, exception handling, pre/post processors). However, there are known limitations in multi-assembly scenarios and certain edge cases documented below.

---

## Cross-Assembly Handler Dispatch (Blocker)

**Status:** Known issue, being tracked for resolution.

This is the primary limitation of MDator in its current form. Each assembly that references MDator gets its own `GeneratedMediator` with a compile-time switch that only covers handlers **defined in that assembly**. The `IMediator` registration uses `TryAdd`, so whichever assembly's module initializer runs first wins.

**What this means in practice:**

- If your composition root (e.g., the host project) has no handlers of its own, its `GeneratedMediator` has an empty switch and every request falls through to the runtime fallback path.
- The runtime fallback path (via `RuntimeDispatch`) resolves handlers from DI using `MakeGenericMethod`. This **works correctly** because each assembly's module initializer still registers its handlers in DI -- it is just slower than the compile-time switch.
- Pipeline behaviors are also chained correctly in the fallback path.

**Workaround:** For single-assembly applications (where all handlers are in the same project that calls `AddMDator`), this limitation does not apply -- the compile-time switch covers all handlers. For multi-assembly solutions, the runtime fallback ensures correct behavior at the cost of the compile-time dispatch optimization.

See [Cross-Assembly Scenarios](Cross-Assembly-Scenarios) for a detailed explanation and design options.

---

## Open Generic Handlers

Open generic handlers (e.g., `RevertEntityCommandHandler<TEntity> : IRequestHandler<RevertEntityCommand<TEntity>, Result>`) are discovered by the source generator but are intentionally excluded from the compile-time switch. They fall through to the DI runtime fallback path, which resolves them correctly via `MakeGenericMethod`.

The `MDatorConfiguration.RegisterGenericHandlers` property exists for source compatibility with MediatR v12 migration but does not change generator behavior -- open generics are always discovered and registered in DI.

---

## Single Handler Per Request Type

Each request type (implementing `IRequest<TResponse>` or `IRequest`) should have exactly one handler. If multiple handlers are registered for the same request type:

- The source generator takes the first one discovered for the compile-time switch.
- No diagnostic warning or error is emitted.
- The behavior is undefined -- the "wrong" handler may be selected.

A future version will emit a compile-time diagnostic for duplicate handlers.

---

## Exception Handling Scope

Exception wrapping via `IRequestExceptionHandler` and `IRequestExceptionAction` is only generated for requests-with-response (types implementing `IRequest<TResponse>`). Void requests (implementing `IRequest`) do not currently get exception wrapping in the generated pipeline.

If you need exception handling for void requests, use a pipeline behavior to catch and handle exceptions manually.

---

## No Compile-Time Diagnostics Yet

MDator does not currently emit compile-time warnings or errors for common mistakes:

- Missing handler for a request type
- Duplicate handlers for the same request type
- Open behavior attribute referencing a type that does not implement `IPipelineBehavior<,>` or `IStreamPipelineBehavior<,>`
- `[assembly: OpenBehavior(...)]` on a type that is not an open generic

These diagnostics are planned for a future release. Currently, missing handlers will result in a runtime exception when `Send` is called.

---

## Summary

| Limitation | Severity | Workaround |
|---|---|---|
| Cross-assembly handler dispatch | Moderate | Runtime fallback works correctly; single-assembly projects unaffected |
| Open generic handlers | Low | Handled via DI runtime fallback automatically |
| Single handler per request | Low | Ensure one handler per request type |
| Exception handling for void requests | Low | Use a pipeline behavior instead |
| No compile-time diagnostics | Low | Runtime errors surface issues; diagnostics planned |

---

**Previous:** [Samples Walkthrough](Samples-Walkthrough) | **Next:** [Troubleshooting & FAQ](Troubleshooting-and-FAQ)
