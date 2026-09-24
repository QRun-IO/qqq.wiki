# Building locally

> **QQQ 4.0 release.** Final `4.0.0` is available. See [QQQ 4.0](QQQ-4.0) for release scope and migration guidance.

## Choose a reference application

The QQQ repository includes an H2 sample with seeded local data. The separate qqq-app-starter demonstrates a small MySQL application. Both target Java 21; their source READMEs give the commands for the checked-out revision.

## Build the 4.0 sample

```bash
git clone https://github.com/QRun-IO/qqq.git
cd qqq
git checkout v4.0.0
mvn clean install
mvn -f qqq-sample-project/pom.xml -Pacceptance-tests -Dqqq.frontend.material-dashboard.version=0.41.0 clean verify
mvn -f qqq-sample-project/pom.xml -Dqqq.frontend.material-dashboard.version=0.41.0 exec:java \
  -Dexec.mainClass=com.kingsrook.sampleapp.SampleJavalinServer \
  -Dqqq.sample.mockAuthentication=true
```

The sample is a separate Maven project, outside the root reactor. Building the framework first supplies its matching dependencies. Framework integration tests require Docker; sample acceptance also needs a locally installed Chrome or Chrome for Testing. Allow time for the first dependency download and full build.

Follow the [sample README](https://github.com/QRun-IO/qqq/tree/v4.0.0/qqq-sample-project) for the server command and authentication settings for that source revision. The server class is com.kingsrook.sampleapp.SampleJavalinServer, and the local dashboard is at http://localhost:8000/.

## Explore the sample

Open People App, then Greetings App, then Person. Inspect a seeded record and the Greet Interactive process. The H2 database is temporary sample data; restarting the sample recreates it. Use local mock authentication only with sample data, and configure real authentication before exposing an application.

## Sample startup and acceptance

Run these checks from the repository root of the v4.0.0 checkout:

```bash
mvn clean install
mvn -f qqq-sample-project/pom.xml -Pacceptance-tests -Dqqq.frontend.material-dashboard.version=0.41.0 clean verify
python3 qqq-sample-project/verify-feature-coverage.py --report-only
```

The acceptance profile needs Java 21, Docker and a locally installed Chrome or Chrome for Testing. It runs browser, packaged-launcher and CLI checks plus disposable MySQL, PostgreSQL and MongoDB fixtures. The running application still uses seeded H2; provider integration tests are separate from its interactive examples. The tests own their servers, browser profile and containers. No downstream application, shared database, provider account or external sign-off is required for these checks.

The sample uses the `SampleJavalinServer` launch command and local mock-authentication option shown above. `ConfigFileBasedSampleJavalinServer` loads the same application and bundled metadata, with an optional directory containing only additional YAML/JSON metadata. Invalid files and duplicate table names fail startup; adding metadata does not create SQL tables. `IsolatedSpaServer` serves a public SPA at `/` and an authenticated private SPA at `/private/`. Use the matching sample README for its packaged-JAR commands and public demonstration credentials; these modes are not production authentication configurations.

Ordinary `mvn -f qqq-sample-project/pom.xml test` is a lightweight unit-test run, not the acceptance profile. Use the profile for the sample's `verify` or `install`, because its coverage gate includes packaged launchers. The report-only ledger command reports outstanding gaps; it does not certify complete coverage. The 48 source-coverage groups and separate `train.bom` coverage group ([#627](https://github.com/QRun-IO/qqq/issues/627)) are deferred beyond 4.0 under [#534](https://github.com/QRun-IO/qqq/issues/534); the ledger continues to report them separately from release acceptance.

To verify the public versions from a clean committed checkout with Python 3.12 or later:

```bash
python3 qqq-sample-project/verify-published.py 4.0.0 --material-version 0.41.0
```

This uses a new Maven cache and runs the sample acceptance profile against published artifacts. Its feature-ledger report does not certify the deferred groups. Use `--require-complete-coverage` only when that separate comprehensive gate is required.

## Association sample and Copy preview

The 4.0 sample includes **Person → pets → Pet → notes → Pet Note**, with seeded notes available under **Greetings App → Pet Note**. Expanded reads use exact group names `pets` and `notes`; a known empty group remains `[]`. On replacement UPDATE, an omitted group stays unchanged and an explicit empty group requests deletion with the required child permissions. Descendants are deleted before ancestors, but a later failure can leave earlier writes changed without a supported caller transaction and rollback.

The Next frontend under acceptance adds an explicit Base/Full Copy choice: Base prepares a new Person only; Full includes its pets and notes in one editable draft tree and one Save. This is a Next frontend preview, not the Material Dashboard 0.41.0 flow. Permissions, fresh identities, readable values and ordinary INSERT rules still apply; one request does not promise atomic rollback. See the [Copy contract](https://www.qrun.io/docs/guides/apps#next-frontend-copy-preview) and [association sample](https://www.qrun.io/docs/guides/tables#association-sample).

These scenarios do not establish complete sample feature coverage. See the tagged feature ledger and [#534](https://github.com/QRun-IO/qqq/issues/534) for deferred coverage.

## Start your own application

The [app starter](https://github.com/QRun-IO/qqq-app-starter) contains a MySQL schema, environment settings, and a runnable server. Verify its dependency version against [release status](https://www.qrun.io/docs/migration/version-upgrades). The qctl production scaffold is maintained separately and is not one of the three QBit templates delivered with 4.0.

Continue with [core concepts](https://www.qrun.io/docs/getting-started/concepts) and [tables](https://www.qrun.io/docs/guides/tables).


## Prerequisites and gates

Use Java 21 and Maven 3.8 or later; verify both `java -version` and `mvn -version`. Git supplies the source checkout. Framework integration tests require Docker and access to dependency registries. The public sample does not require internal credentials or installation of the legacy dev-tool scripts.

The root reactor has 18 coordinates (two POMs and 16 JARs). The sample is a separate Maven build. The dashboard is a separately versioned dependency, not a frontend directory inside the core reactor.

For the v4.0.0 checkout, run `mvn clean install` from the root and `mvn -f qqq-sample-project/pom.xml -Pacceptance-tests -Dqqq.frontend.material-dashboard.version=0.41.0 clean verify` separately. The selected POMs define Checkstyle and module-specific JaCoCo baselines. Inspect each module's `target/surefire-reports` and coverage reports after failures. Test skipping is not release verification.

For a focused module iteration, `mvn -pl qqq-backend-core -am clean verify` builds that module and its reactor dependencies. Complete the root and sample gates before release.
