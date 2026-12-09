# Jenkins CI for Gradle services

This pipeline supports single-module Spring Boot services that keep `build.gradle`, `gradlew` and `Jenkinsfile` at the repository root. The Linux agent needs the `linux` label, Git, Java 21 and, for Nexus publishing, `curl` and `cmp`. The Gradle Wrapper supplies the project’s Gradle version.

## Set up the job

Create a Pipeline job with **Pipeline script from SCM**, select Git, and point it at the project repository and the branch you want it to build. Use `Jenkinsfile` as the script path. With both job parameters blank, the job checks out the selected commit into a clean workspace, runs `./gradlew --no-daemon build jacocoTestReport`, publishes JUnit results, and archives the executable JAR after success. The first run may be needed to register the parameters in Jenkins.

## Enable SonarQube

Configure `SONAR_HOST_URL` as a Jenkins environment variable. Use the address reachable from the build agent, for example `http://sonarqube:9000` on the shared Docker network. Create a SonarQube project and store its project analysis token as a Jenkins **Secret text** credential with ID `sonarqube-<project-key>`. Set `SONAR_PROJECT_KEY` when running the job. The scanner imports JaCoCo coverage and waits for the Quality Gate. The build fails if the gate fails or the scanner cannot obtain a result.

With SonarQube Community Build, dedicate the SonarQube project to the branch you intend to analyze. For a CI experiment on another branch, use a separate test project and token.

## Enable Nexus publishing

Configure `NEXUS_CI_REPOSITORY_URL` as a Jenkins environment variable, for example `http://nexus:8081/repository/ci-builds` on the shared Docker network. Use a raw hosted repository with redeploy disabled. Store a Nexus **Username with password** credential with ID `nexus-ci-publisher`, with PUT and read permissions scoped to that repository. Limit access to the credential to jobs executing trusted branches.

Provide `SONAR_PROJECT_KEY` and set `NEXUS_ARTIFACT_PATH` to a unique lowercase service slug, such as `orders-api`. Use one publishing job per slug. The pipeline publishes only after a green Quality Gate, using `<slug>/<commit>/<build-number>/<jar-name>` as the repository path. It downloads the upload and compares it byte for byte with the original JAR.

## Verify a new job

1. Run with both parameters blank. Check the Jenkins tests and downloadable JAR.
2. Set `SONAR_PROJECT_KEY`. Check the gate result and JaCoCo coverage in SonarQube.
3. Set both parameters. Check the Nexus path and the `Published and verified` log line.
4. On a dedicated test project, force a gate failure and confirm that Jenkins reports the tests and skips Nexus publishing. Restore the original gate afterward.
