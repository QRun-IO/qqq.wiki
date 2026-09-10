# Developer onboarding

> **4.0 release review — September 10, 2026.** The documented published candidate is `4.0.0-RC.2`. Final `4.0.0` is not yet published. See [QQQ 4.0](QQQ-4.0) for scope and acceptance gates.

Use [Building Locally](Building-Locally) to verify Java 21, Maven, Docker, the framework build, and the sample. A public source build does not require macOS, Homebrew, 1Password, or QRun organization credentials. Internal deployment and publication access are separate maintainer responsibilities.

## Learn the source structure

Read [Core Modules](Core-Modules), then inspect the sample metadata provider, Person table, and greeting process. Use the [hosted guides](https://www.qrun.io/docs) for table, process, app, testing, and migration examples. Follow the repository's `CODE_STYLE.md` and scoped build instructions.

## Contribute

Choose a bounded issue, create a feature branch from the intended target, and preserve unrelated work. Normal development targets `develop`; current 4.0 stabilization targets `release/4.0.x`. Run the relevant local checks, then complete full required release gates when preparing a candidate. Submit a signed conventional commit and a pull request describing behavior, tests, and any migration impact. Satisfy the current branch protection and code-owner review requirements before merging.

See [Contribution Guidelines](Contribution-Guidelines), [Code Review Standards](Code-Review-Standards), and [Testing](Testing).
