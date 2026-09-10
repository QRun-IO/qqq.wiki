# QQQ 4.0 FAQ

> **4.0 release review — September 10, 2026.** The documented published candidate is `4.0.0-RC.2`. Final `4.0.0` is not yet published. See [QQQ 4.0](QQQ-4.0) for scope and acceptance gates.

## Is qqq really free?

Review the LICENSE, NOTICE, and individual source-file headers in the exact framework release and each dependency you select. The repository-level license does not replace component-specific materials. See https://www.qrun.io/licensing for the source links.

## How long does it take to learn qqq?

Start with the source-based sample, then build one table and one backend process. Learning time depends on your Java experience and application requirements; the documentation does not promise a fixed setup time.

## What programming language does qqq use?

QQQ 4.0 targets Java 21. Application metadata and custom backend steps are Java classes; Maven manages framework dependencies.

## What databases does qqq support?

The 4.0 modules include relational, MongoDB, SQLite, file-system, S3, and REST backends. Operations and query support vary by backend. A shared action interface does not guarantee cross-backend joins or transactions.

## Can I self-host qqq applications?

Yes. Build a Java application and run it on infrastructure you control. You configure the database, authentication, TLS, backups, monitoring, and deployment process.

## Can I customize the generated UI?

The metadata-driven dashboard supports table layouts, apps, processes, and widgets. Custom frontend work is possible through the application middleware/API contract. The dashboard version remains 0.40.0 for this release train.

## How does qqq handle security?

Configure authentication, permissions, validation, and operational controls explicitly. Test allowed and denied access across every entry point. Framework facilities do not guarantee that an application cannot bypass its intended controls.

## Does qqq support multi-tenancy?

Tenant isolation is an application design responsibility. Select an isolation model, apply tenant constraints consistently, and test cross-tenant access through queries, processes, exports, and integrations.

## Does qqq support GraphQL?

Automatic GraphQL generation is not part of the verified QQQ 4.0 release scope. Any GraphQL adapter requires a separately implemented and tested integration.

## How does qqq handle background jobs and workflows?

QQQ provides processes with Java backend steps and scheduling facilities. Queue delivery, retry policy, idempotency, and recovery depend on the selected implementation and application design.

## How often is qqq updated?

Consult repository tags and release notes for actual releases. The current documented published candidate is 4.0.0-RC.2; final 4.0.0 is not yet available.

## Can I create my own qBits?

Yes. Start with the application, data, or extension template, choose your own Maven coordinates, implement the metadata producer, and test it in a host application. See https://www.qrun.io/docs/tutorials/first-qbit.

## How do I install a qBit?

Use a qBit's verified Maven coordinates and version, then register its metadata producer in the host application. Follow that component's README. A catalog preview is not an installable package.
