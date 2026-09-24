# Public API overview

> **QQQ 4.0 release.** Final `4.0.0` is available. See [QQQ 4.0](QQQ-4.0) for release scope and migration guidance.

Use the classes and interfaces in the selected source revision. Earlier versions of this wiki contained illustrative signatures that did not match the implementation; those snippets have been removed.

| Topic | Current reference |
|---|---|
| Tables and fields | [Table guide](https://www.qrun.io/docs/guides/tables) |
| Java backend steps | [Process guide](https://www.qrun.io/docs/guides/processes) |
| Apps and dashboard | [App guide](https://www.qrun.io/docs/guides/apps) |
| Record entities and annotations | [Annotation reference](https://www.qrun.io/docs/reference/annotations) |
| Backend SPI | [Backend extensions](https://www.qrun.io/docs/extending/backends) |
| HTTP/API integration | [API reference](https://www.qrun.io/docs/reference/api) |
| Configuration | [Configuration reference](https://www.qrun.io/docs/reference/configuration) |
| Breaking APIs and migration | [QQQ 4.0](QQQ-4.0) |

`QTableMetaData` and `QProcessMetaData` are classes, not annotations. `QRecord` is a class; typed record entities extend `QRecordEntity`. A `BackendStep` implements `void run(RunBackendStepInput, RunBackendStepOutput)`. `QContext` must be initialized appropriately and cleared after a manually managed scope.

A core dependency alone does not install an HTTP contract or create an application. Follow the sample server or your application's middleware setup. Automatic GraphQL generation is outside the verified 4.0 scope. Use `QLogger` and the actual `logPair` helper contract for structured values; inspect source imports rather than copying invented overloads.
