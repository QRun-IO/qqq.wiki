# Contribution guidelines

> **4.0 release review — September 10, 2026.** The documented published candidate is `4.0.0-RC.2`; final `4.0.0` is not yet published. [Release scope and migration](QQQ-4.0).

Contributions include code, tests, documentation, reproducible bug reports, and concrete feature proposals. Find or create a relevant issue and explain the use case before beginning a broad or breaking change.

## Development path

1. Clone the public repository or your fork and follow [Building Locally](Building-Locally). Java 21, Maven, Git, and Docker for framework integration tests are the baseline; internal credentials are not required for the public sample.
2. Create a feature branch from the intended target. Normal work targets `develop`; coordinate 4.0 stabilization against `release/4.0.x`.
3. Implement the bounded change using actual source interfaces and existing module patterns. Preserve unrelated work and component license materials.
4. Run relevant tests and the required build, Checkstyle, and module-specific coverage gates. Include the separate sample, starter, or template integration checks when affected.
5. Create signed conventional commits and a PR describing the resulting behavior, issue, migration impact, and actual validation evidence.
6. Address review findings and satisfy required CI and code-owner approvals before merging.

Do not include secrets or private application data in examples, logs, reports, or screenshots. Use minimal reproducible examples. Review and support timing depends on maintainer availability and any separately agreed support terms.

Documentation should name the source version, distinguish preview from released behavior, and provide commands that work against that source. See [Code Review Standards](Code-Review-Standards), [Testing](Testing), and [Release Flow](Release-Flow).
