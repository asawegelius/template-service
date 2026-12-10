# Jenkins CI for Gradle services

This pipeline supports single-module Spring Boot services that keep `build.gradle`, `gradlew` and `Jenkinsfile` at the repository root. The Linux agent needs the `linux` label, Git, Java 21 and, for Nexus publishing, `curl` and `cmp`. The Gradle Wrapper supplies the project’s Gradle version.

## Before you start

| Scope | Who can do it | What to have ready |
| --- | --- | --- |
| Shared CI infrastructure | Jenkins/Nexus administrator | Online Linux agent, agent-reachable service URLs, and the raw hosted repository if publishing is enabled |
| Per service | Repository maintainer and Jenkins job owner | Repository URL, trusted branch, unique SonarQube project key, and optional unique Nexus service slug |
| Credentials | Authorized Jenkins and SonarQube operators | A project-scoped analysis token and, for publishing, a Nexus publisher credential. Record credential IDs only. |

An operator or agent can use the checks below in order. If a required permission or credential is unavailable, record which setting is missing and who can provide it. Build-only verification can proceed independently.

## Set up the job

Create a Pipeline job with **Pipeline script from SCM**, select Git, and point it at the project repository and the branch you want it to build. Use `Jenkinsfile` as the script path. For a public repository, leave checkout credentials empty. For a private repository, select a read-only Git credential for that repository in the job’s SCM settings. With both job parameters blank, the job checks out the selected commit into a clean workspace, runs `./gradlew --no-daemon build jacocoTestReport`, publishes JUnit results, and archives the executable JAR after success. The first run may be needed to register the parameters in Jenkins.

## Enable SonarQube

A Jenkins administrator can configure `SONAR_HOST_URL` under **Manage Jenkins → System → Global properties → Environment variables**. Use the address reachable from the build agent, for example `http://sonarqube:9000` on the shared Docker network. Create a SonarQube project and store its project analysis token as a Jenkins **Secret text** credential with ID `sonarqube-<project-key>`. Set `SONAR_PROJECT_KEY` when running the job. The scanner imports JaCoCo coverage and waits for the Quality Gate. The build fails if the gate fails or the scanner cannot obtain a result.

With SonarQube Community Build, dedicate the SonarQube project to the branch you intend to analyze. For a CI experiment on another branch, use a separate test project and token.

## Enable Nexus publishing

Configure `NEXUS_CI_REPOSITORY_URL` as a Jenkins environment variable, for example `http://nexus:8081/repository/ci-builds` on the shared Docker network. Use a raw hosted repository with redeploy disabled. In Nexus, give the service account a role scoped to the target raw repository. For `ci-builds`, grant `nx-repository-view-raw-ci-builds-edit` (HTTP PUT) and `nx-repository-view-raw-ci-builds-read` (download verification). Save that account in Jenkins as **Username with password** with ID `nexus-ci-publisher`. Limit access to the credential to jobs executing trusted branches.

Provide `SONAR_PROJECT_KEY` and set `NEXUS_ARTIFACT_PATH` to a unique lowercase service slug, such as `orders-api`. Use one publishing job per slug. The pipeline publishes only after a green Quality Gate, using `<slug>/<commit>/<build-number>/<jar-name>` as the repository path. It downloads the upload and compares it byte for byte with the original JAR.

## Verify a new job

Run the following checks before relying on the job to publish artifacts. For template changes, repeat them on a service generated from the template with its own name, project key and slug.

1. Run with both parameters blank. Check the Jenkins tests and downloadable JAR.
2. Set `SONAR_PROJECT_KEY`. Check the gate result and JaCoCo coverage in SonarQube.
3. Set both parameters. Check the Nexus path and the `Published and verified` log line.
4. Set `NEXUS_ARTIFACT_PATH` with `SONAR_PROJECT_KEY` blank. Confirm the job fails before any upload.
5. With both parameters set on a dedicated SonarQube test project, force a gate failure and confirm that Jenkins keeps the test results, skips the publish stage, and creates no Nexus artifact for that build number. Restore the original gate and confirm a green run.

Record the tested commit, Jenkins build URL and result, SonarQube project and gate result (when enabled), and Nexus path (when published). Include those references in the PR or service onboarding record. Keep credential values out of the evidence.
