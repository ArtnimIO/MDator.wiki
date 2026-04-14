# Samples Walkthrough

## Overview

MDator ships with two sample applications and a shared domain project in the `samples/` directory. Together they demonstrate every MDator feature end-to-end.

```
samples/
  Samples.slnx
  Directory.Build.props
  MDator.Samples.Domain/          # Shared models and repository interfaces (no MDator dependency)
  MDator.Samples.Console/         # Interactive menu app — one demo per feature
  MDator.Samples.WebApi/          # ASP.NET Core Minimal API with vertical slices
```

Both sample apps reference `MDator.Samples.Domain` for domain models and repository contracts. The domain project has no MDator dependency whatsoever, keeping it infrastructure-agnostic.

---

## MDator.Samples.Domain

The domain project defines the shared types used by both samples:

**Models:**

| Type | Description |
|---|---|
| `Product` | Product entity with `Id`, `Name`, `Sku`, `Description`, `Price`, `StockQuantity`, `CategoryId`, and timestamps. |
| `Category` | Simple entity with `Id`, `Name`, and `Description`. |
| `StockAlert` | Alert record with `ProductId`, `AlertType` (LowStock, OutOfStock, Restocked), `Threshold`, and `CurrentQuantity`. |

**Repository interfaces:**

| Interface | Key methods |
|---|---|
| `IProductRepository` | `GetByIdAsync`, `GetAllAsync`, `SearchAsync`, `AddAsync`, `UpdateAsync`, `DeleteAsync` |
| `ICategoryRepository` | `GetByIdAsync`, `GetAllAsync`, `AddAsync` |
| `IStockAlertRepository` | `GetRecentAsync`, `AddAsync` |

Because the domain project has no MDator reference, it is a clean example of how MDator does not leak into your domain layer.

---

## Console Sample

The console sample is an interactive menu application. Each menu item runs a self-contained demo that creates its own DI container, registers MDator, and exercises a specific feature.

```
MDator.Samples.Console/
  Program.cs                       # Menu loop
  Features/
    BasicRequestsDemo.cs
    NotificationsDemo.cs
    PipelineBehaviorsDemo.cs
    StreamingDemo.cs
    ValidationDemo.cs
    ExceptionHandlingDemo.cs
    PrePostProcessorsDemo.cs
  Infrastructure/
    InMemoryRepositories.cs        # Simple in-memory implementations
```

### 1. Basic Requests (Menu item 1)

Demonstrates the three `Send` overloads:

- **Command with response** -- `CreateProductCommand : IRequest<Product>` creates a product and returns it.
- **Query** -- `GetProductByIdQuery : IRequest<Product>` fetches a product by ID.
- **Void request** -- `DeleteProductCommand : IRequest` deletes a product with no return value.

Each request has its own handler class. The demo creates the DI container, sends each request, and prints the result.

### 2. Notifications (Menu item 2)

Demonstrates `Publish` with multi-handler fanout and different publisher strategies:

- **Three handlers** for `ProductCreatedNotification`: `InventoryIndexer`, `AuditLogger`, and `EmailSender`.
- **ForEachAwaitPublisher** (default) -- runs handlers sequentially.
- **TaskWhenAllPublisher** -- runs handlers concurrently.

The demo publishes the same notification twice with different publisher configurations so you can see both strategies in action.

### 3. Pipeline Behaviors (Menu item 3)

Demonstrates open and closed pipeline behaviors:

- **Two open behaviors** declared via assembly-level attributes with explicit ordering:
  ```csharp
  [assembly: MDator.OpenBehavior(typeof(DemoLoggingBehavior<,>), Order = 0)]
  [assembly: MDator.OpenBehavior(typeof(DemoTimingBehavior<,>), Order = 1)]
  ```
  The logging behavior (Order=0) wraps outermost; the timing behavior (Order=1) wraps inside it.
- **One closed behavior** -- `ProductCommandAuditBehavior : IPipelineBehavior<CreateProductCommand, Product>` only wraps `CreateProductCommand`.
- The demo sends `GetAllProductsQuery` (open behaviors only) and `CreateProductCommand` (open + closed behaviors) to show the difference.

### 4. Streaming (Menu item 4)

Demonstrates `CreateStream` with `IAsyncEnumerable<T>`:

- `StreamAllProductsQuery : IStreamRequest<Product>` produces products one at a time with a simulated 100ms delay.
- The demo seeds 20 products, then streams them with `await foreach`, printing each as it arrives.

### 5. Validation (Menu item 5)

Demonstrates a FluentValidation pipeline behavior:

- `CreateProductCommandValidator` validates name (not empty), SKU (not empty), and price (greater than zero).
- `DemoValidationBehavior<TRequest, TResponse>` is an open generic behavior registered at runtime via `cfg.AddBehavior(typeof(IPipelineBehavior<,>), typeof(DemoValidationBehavior<,>))`.
- The demo sends a valid request (succeeds) and an invalid request with empty name and negative price (throws `ValidationException`).

### 6. Exception Handling (Menu item 6)

Demonstrates `IRequestExceptionHandler` and `IRequestExceptionAction`:

- `InsufficientStockExceptionHandler` catches `InsufficientStockException` and converts it to a `ReduceStockResult` error response via `state.SetHandled(...)`.
- `StockExceptionLoggingAction` observes all exceptions on `ReduceStockCommand` for logging, always running regardless of whether the exception was handled.
- The demo reduces stock successfully, then attempts to reduce beyond available quantity, showing the exception being caught and converted to a result rather than propagating.

### 7. Pre/Post Processors (Menu item 7)

Demonstrates `IRequestPreProcessor` and `IRequestPostProcessor`:

- `AuditPreProcessor` logs request details before the handler runs.
- `AuditPostProcessor` logs the created product after the handler completes.
- Both target `CreateProductCommand` specifically.
- The demo shows the pipeline order: open behaviors enter, then pre-processor, then handler, then post-processor, then open behaviors exit.

---

## WebApi Sample

The WebApi sample is an ASP.NET Core Minimal API application organized using the vertical slice pattern. It uses EF Core (in-memory provider) for persistence and demonstrates how MDator integrates in a real web application.

### Project Layout

```
MDator.Samples.WebApi/
  Program.cs                        # DI setup, seed data, endpoint mapping
  requests.http                     # HTTP client file for testing
  Behaviors/
    LoggingBehavior.cs              # Open — logs request entry/exit
    ValidationBehavior.cs           # Open — FluentValidation integration
    TransactionBehavior.cs          # Open — wraps commands in DB transactions
    StockAuditBehavior.cs           # Closed — audits AdjustStockCommand only
  ExceptionHandling/
    ProductNotFoundHandler.cs       # Exception handler + custom exception
    ExceptionLoggingAction.cs       # Exception action for logging
  Features/
    Products/
      CreateProduct.cs              # Request + validator + handler + endpoint
      UpdateProduct.cs
      DeleteProduct.cs
      GetProduct.cs
      ListProducts.cs
      SearchProducts.cs
      StreamProducts.cs
    Categories/
      CreateCategory.cs
      GetCategory.cs
      ListCategories.cs
    Stock/
      AdjustStock.cs
      GetStockAlerts.cs
      StreamStockAlerts.cs
  Notifications/
    ProductCreated.cs               # Notification + handlers
    StockLevelChanged.cs
    LowStockDetected.cs
  Processors/
    RequestTimingPreProcessor.cs    # Pre-processor for CreateProductCommand
    ResponseEnrichmentPostProcessor.cs  # Post-processor for CreateProductCommand
  Infrastructure/
    AppDbContext.cs                  # EF Core DbContext
    Repositories/                   # EF Core repository implementations
```

### Open Behaviors in Program.cs

Three open behaviors are declared at the assembly level and their order determines the pipeline:

```csharp
[assembly: MDator.OpenBehavior(typeof(LoggingBehavior<,>), Order = 0)]
[assembly: MDator.OpenBehavior(typeof(ValidationBehavior<,>), Order = 1)]
[assembly: MDator.OpenBehavior(typeof(TransactionBehavior<,>), Order = 2)]
```

This means every request passes through logging first, then validation, then transaction management, before reaching the handler. The `TransactionBehavior` selectively wraps only request types whose names end with "Command".

### Vertical Slice Pattern

Each feature file contains everything for that operation in a single file:

1. **Request** (`record`) -- the message type
2. **Validator** (optional) -- FluentValidation rules
3. **Handler** -- the business logic
4. **Endpoint** -- the ASP.NET Core Minimal API route

For example, `CreateProduct.cs` contains `CreateProductCommand`, `CreateProductValidator`, `CreateProductHandler`, and `CreateProductEndpoint` -- all in one file. This keeps related code together and makes features easy to find.

### Testing with requests.http

The `requests.http` file contains pre-built HTTP requests for all endpoints. It can be used directly in Visual Studio, Rider, or VS Code with the REST Client extension. Requests include:

- Product CRUD operations
- Product search and streaming
- Stock adjustments (including triggering low-stock alerts)
- Category management

### Notification Chains

The WebApi sample demonstrates cascading notifications:

1. Creating a product publishes `ProductCreatedNotification`, which is handled by `ProductCreatedIndexHandler` and `ProductCreatedAuditHandler`.
2. Adjusting stock publishes `StockLevelChangedNotification`, which is handled by `StockLevelChangedHandler`.
3. If stock drops below threshold, the handler publishes `LowStockDetectedNotification`, which triggers `LowStockAlertHandler`.

This demonstrates notification-to-notification chains where one handler publishes further notifications.

---

## Feature Matrix

| MDator Feature | Console Menu Item | WebApi Endpoint(s) |
|---|---|---|
| Request with response | 1 - Basic Requests | `POST /products`, `GET /products/{id}`, etc. |
| Void request | 1 - Basic Requests | `DELETE /products/{id}` |
| Notifications | 2 - Notifications | `POST /products` (triggers ProductCreated) |
| Notification chains | -- | `POST /stock/{id}/adjust` (StockLevelChanged -> LowStockDetected) |
| Publisher strategies | 2 - Notifications | Configured in `Program.cs` |
| Open behaviors (ordered) | 3 - Pipeline Behaviors | Logging, Validation, Transaction in `Program.cs` |
| Closed behaviors | 3 - Pipeline Behaviors | `StockAuditBehavior` wraps `AdjustStockCommand` |
| Streaming (`IAsyncEnumerable`) | 4 - Streaming | `GET /products/stream`, `GET /stock/alerts/stream` |
| FluentValidation | 5 - Validation | `POST /products`, `PUT /products/{id}` |
| Exception handlers | 6 - Exception Handling | `GET /products/{id}` (ProductNotFound) |
| Exception actions | 6 - Exception Handling | `GET /products/{id}` (logging action) |
| Pre-processors | 7 - Pre/Post Processors | `POST /products` (timing) |
| Post-processors | 7 - Pre/Post Processors | `POST /products` (enrichment) |

---

## Running the Samples

### Console Sample

```bash
cd samples/MDator.Samples.Console
dotnet run
```

Select a numbered option from the interactive menu to run each demo. Press any key to return to the menu after each demo completes.

### WebApi Sample

```bash
cd samples/MDator.Samples.WebApi
dotnet run
```

The API starts on `http://localhost:5000`. Use the included `requests.http` file, `curl`, or any HTTP client to exercise the endpoints. The application seeds five products and two categories on startup.

### Both via Solution

```bash
cd samples
dotnet build Samples.slnx
```

---

**Previous:** [API Reference](API-Reference) | **Next:** [Known Limitations](Known-Limitations)
