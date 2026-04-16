# Known Limitations

## Overview

MDator covers the full MediatR API surface (requests, notifications, pipeline behaviors, streaming, exception handling, pre/post processors) for both single-assembly and multi-assembly projects. Cross-assembly requests are dispatched at compile time via automatic `[assembly: KnownRequest]` propagation. The limitations below cover remaining edge cases.

---

## Exception Handlers Not Fused for Cross-Assembly Requests

Same-assembly requests get compile-time exception handler/action blocks because the generator sees the `IRequestExceptionHandler<TReq, TResp, TEx>` class declarations. Cross-assembly pipelines cannot know which exception types are handled, so they omit exception blocks entirely.

**Workaround:** Handle exceptions inside the handler itself or via a pipeline behavior.

---

## Notification Fallback Silently Drops Unknown Types

When `Publish<T>` is called with a notification type not in the compile-time switch (and not advertised via `[assembly: KnownRequest]`), the generated code returns `Task.CompletedTask` -- silently dropping the notification. There is no `RuntimeDispatch.PublishFallback` equivalent.

This does **not** affect notifications from assemblies that reference the full MDator package (those are automatically advertised). It only affects truly dynamic notification types.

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
| Exception handlers not fused cross-assembly | Low | Use pipeline behavior or handle in handler |
| Notification fallback drops unknown types | Low | Only affects dynamic types; referenced assemblies are auto-discovered |
| Open generic handlers | Low | Handled via DI runtime fallback automatically |
| Single handler per request | Low | Ensure one handler per request type |
| Exception handling for void requests | Low | Use a pipeline behavior instead |
| No compile-time diagnostics | Low | Runtime errors surface issues; diagnostics planned |

---

**Previous:** [Samples Walkthrough](Samples-Walkthrough) | **Next:** [Troubleshooting & FAQ](Troubleshooting-and-FAQ)
