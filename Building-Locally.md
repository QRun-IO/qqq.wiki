# Building locally

> **4.0 release review — September 10, 2026.** The documented published candidate is `4.0.0-RC.2`. Final `4.0.0` is not yet published. See [QQQ 4.0](QQQ-4.0) for scope and acceptance gates.

## Choose a reference application

The QQQ repository includes an H2 sample with seeded local data. The separate qqq-app-starter demonstrates a small MySQL application. Both target Java 21; their source READMEs give the commands for the checked-out revision.

## Build the 4.0 sample

```bash
git clone https://github.com/QRun-IO/qqq.git
cd qqq
git checkout 338fd27ed8d4f45c9673ef410fc38069f5db6062
mvn clean install
mvn -f qqq-sample-project/pom.xml clean verify
mvn -f qqq-sample-project/pom.xml exec:java \
  -Dexec.mainClass=com.kingsrook.sampleapp.SampleJavalinServer \
  -Dqqq.sample.mockAuthentication=true
```

The sample is a separate Maven project, outside the root reactor. Building the framework first supplies its matching dependencies. Framework integration tests require Docker. Allow time for the first dependency download and full build.

Follow the [sample README](https://github.com/QRun-IO/qqq/tree/338fd27ed8d4f45c9673ef410fc38069f5db6062/qqq-sample-project) for the server command and authentication settings for that source revision. The server class is com.kingsrook.sampleapp.SampleJavalinServer, and the local dashboard is at http://localhost:8000/.

## Explore the sample

Open People App, then Greetings App, then Person. Inspect a seeded record and the Greet Interactive process. The H2 database is temporary sample data; restarting the sample recreates it. Use local mock authentication only with sample data, and configure real authentication before exposing an application.

## Start your own application

The [app starter](https://github.com/QRun-IO/qqq-app-starter) contains a MySQL schema, environment settings, and a runnable server. Verify its dependency version against [release status](https://www.qrun.io/docs/migration/version-upgrades). The qctl production scaffold is maintained separately and is not one of the three QBit templates delivered with 4.0.

Continue with [core concepts](https://www.qrun.io/docs/getting-started/concepts) and [tables](https://www.qrun.io/docs/guides/tables).


## Prerequisites and gates

Use Java 21 and Maven 3.8 or later; verify both `java -version` and `mvn -version`. Git supplies the source checkout. Framework integration tests require Docker and access to dependency registries. The public sample does not require internal credentials or installation of the legacy dev-tool scripts.

The root reactor has 18 coordinates (two POMs and 16 JARs). The sample is a separate Maven build. The dashboard is a separately versioned dependency, not a frontend directory inside the core reactor.

Run `mvn clean install` from the root and `mvn -f qqq-sample-project/pom.xml clean verify` separately. The selected POMs define Checkstyle and module-specific JaCoCo baselines. Inspect each module's `target/surefire-reports` and coverage reports after failures. Test skipping is not release verification.

For a focused module iteration, `mvn -pl qqq-backend-core -am clean verify` builds that module and its reactor dependencies. Complete the root and sample gates before release.
