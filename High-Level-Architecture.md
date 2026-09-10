# High-level architecture

> **4.0 release review — September 10, 2026.** The documented published candidate is `4.0.0-RC.2`. Final `4.0.0` is not yet published. See [QQQ 4.0](QQQ-4.0) for scope and acceptance gates.

QQQ applications combine Java metadata and application code. `QInstance` contains tables, backends, processes, apps, and other metadata. Actions operate through typed input/output contracts; Java `BackendStep` classes implement process behavior.

```mermaid
flowchart LR
  Metadata[QInstance metadata] --> Middleware[Configured application entry points]
  Middleware --> Actions[QQQ actions and process steps]
  Actions --> Backends[Backend-specific implementations]
  Backends --> Data[Application data sources]
  Metadata --> Dashboard[Material Dashboard 0.40.0]
```

`QContext` holds thread-local execution state. Application entry points establish context; code that initializes its own context must also clear it. Backends implement `QBackendModuleInterface` and operation-specific interfaces. Supported operations vary by backend.

Metadata producers assemble application definitions; they are Java interfaces with contracts in the selected source. Table metadata does not automatically create the SQL schema. Configure authentication, permissions, validation, and operational controls for the application and test them through every relevant entry point.

See [Core Modules](Core-Modules), [Public API Overview](Public-API-Overview), and the [source reference](https://github.com/QRun-IO/qqq/tree/release/4.0.x/docs).
