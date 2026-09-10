# QQQ 4.0 release and migration

> **4.0 release review — September 10, 2026.** The documented published candidate is `4.0.0-RC.2`. Final `4.0.0` is not yet published. See [QQQ 4.0](QQQ-4.0) for scope and acceptance gates.

## 4.0 release status

QQQ 4.0 is in release-candidate validation. The published candidate is 4.0.0-RC.2; final 4.0.0 has not been released. RC.3 is being prepared. Use an exact published version and verify availability in [Maven Central](https://central.sonatype.com/artifact/com.kingsrook.qqq/qqq-bom-pom).

## Release contents

| Component | 4.0 release target |
|---|---|
| QQQ core | 4.0.0; 18 coordinates: two POMs and 16 JAR modules |
| BOM | com.kingsrook.qqq:qqq-bom-pom |
| QBit build parent | com.kingsrook:qbit-build-parent:2.0.0, after final core |
| Material Dashboard | 0.40.0, independently versioned |
| Sample and starter | Source applications for the matching QQQ version |
| QBit templates | Application, data, and extension scaffolds |

Existing production QBits, qctl, and frontend replacement work are outside this release train. A catalog entry is not proof of 4.0 compatibility. Check each dependency's release notes, POM, and tests.

## Breaking changes

- Javalin packages move from com.kingsrook.qqq.backend.javalin to com.kingsrook.qqq.middleware.javalin.
- PicoCLI packages move from com.kingsrook.qqq.frontend.picocli to com.kingsrook.qqq.middleware.picocli.
- Deprecated APIs are removed; update overrides and method calls to their replacement signatures.
- API-shape cleanups affect context handling, filters, field conversions, backend variants, metadata customizers, route providers, builders, and related utilities.

The [complete 4.0 migration guide](https://github.com/QRun-IO/qqq/blob/f8da5747096cf6185b1707e5c2c0a37310b64965/docs/migration/4.0.adoc) is the authoritative per-API checklist. Use it together with the [changelog](https://github.com/QRun-IO/qqq/blob/release/4.0.x/CHANGELOG.md).

## Upgrade workflow

Create an upgrade branch, import the correct BOM, keep the dashboard version explicit, and inspect mvn dependency:tree for mixed framework versions. Run mvn clean verify, then test your packaged application against the intended database and authentication provider. Verify critical processes, API clients, reports, scheduler work, and denied access in staging.

Release candidates require validation before production adoption. Keep an exact artifact version and a recoverable application/data rollback plan. Changing only a POM version cannot reverse schema or data changes.

## Licensing

Read the LICENSE, NOTICE, and source headers for the exact artifacts and component versions you use. The website does not override those terms or grant a uniform license to every QBit. See [Licensing](https://www.qrun.io/licensing).


## Source review

The migration guide, exact candidate source, and release-member READMEs are the authoritative implementation references. Candidate fixes are tracked in [PR #443](https://github.com/QRun-IO/qqq/pull/443). Documentation previews do not establish Maven publication.

[Build locally](Building-Locally) · [Release flow](Release-Flow) · [Compatibility](Compatibility-Matrix)
