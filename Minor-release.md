## Update versions

When releasing minor version of Spring Boot Starter, we should always include the latest minor version of Camunda BPM available at this moment. For this, check the value of property `camunda.version` in [pom.xml](https://github.com/camunda/camunda-bpm-spring-boot-starter/blob/master/pom.xml).

Also consider updating to the newest version of Spring Boot. If simply updating dependency breaks some tests, then discuss the necessity of update with the project lead.

After this update [Versions Compatibility matrix](https://stage.docs.camunda.org/manual/develop/user-guide/spring-boot-integration/version-compatibility/).

## Adjust and migrate Getting Started guide

Perform the actions described in [Platform Minor Release doc](https://github.com/camunda/camunda-bpm-platform/wiki/Perfoming-a-Minor-Release#adjust-and-migrate-getting-started-guides) for [Spring Boot Get Started Guide](https://docs.camunda.org/get-started/spring-boot/).

## Adjust and migrate examples

Perform the actions described in [Platform Minor Release doc](https://github.com/camunda/camunda-bpm-platform/wiki/Perfoming-a-Minor-Release#adjust-and-migrate-examples) for [Spring Boot examples](https://github.com/camunda/camunda-bpm-examples/tree/master/spring-boot-starter).

## Write the Update Guide

Write the [Update Guide](https://stage.docs.camunda.org/manual/develop/update/spring-boot-starter/) if needed. Ideally, there must be something there already in case not backward compatible changes were made to the codebase.

## Run release build

Check in [CamBPM Jenkins](https://cambpm.ci.camunda.cloud/view/all/job/camunda-bpm-github-orga/job/camunda-bpm-spring-boot-starter/) that the previous CI-build for the chosen branch, eg. master, is green - no compilation or test failures.

Trigger the 'Build Job with Parameters' button with following settings:
- `RELEASE: true`
- `RELEASE_VERSION: 2.3.0`
- `DEVELOPMENT_VERSION: 2.4.0-SNAPSHOT`
- `PUSH_CHANGES: true (default)	`
- `USE_LOCAL_CHECKOUT: false (default)`
- `SKIP_DEPLOY_TO_MAVEN_CENTRAL: false (default)`
- `SKIP_DEPLOY_TO_CAMUNDA_NEXUS: false (default)`

## Release JIRA

to be described...

## Release Maven Central

to be described...

## Release the Staged Docs

Run following Jobs:
* https://app.camunda.com/jenkins/view/camunda%20docs/job/camunda-docs-release%20(manual-latest)/
* https://app.camunda.com/jenkins/view/camunda%20docs/job/camunda-docs-release%20(manual-develop)/
* https://app.camunda.com/jenkins/view/camunda%20docs/job/camunda-docs-release%20(get-started)/

## Publish a blog post