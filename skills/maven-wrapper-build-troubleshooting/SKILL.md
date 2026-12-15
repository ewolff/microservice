# Maven Wrapper Build Troubleshooting

## Purpose
Diagnose Maven Wrapper distribution download and startup failures without changing project dependencies or deleting local caches.

## Safe diagnostic sequence
1. Record the exact `./mvnw` error and the configured Maven distribution from `.mvn/wrapper/maven-wrapper.properties`.
2. Check `mvn -version` to see whether a system Maven installation can bypass wrapper distribution setup.
3. Inspect the relevant `~/.m2/wrapper/dists` directory and parent permissions with `ls -ld`; do not remove cached distributions.
4. If a command fails to create files in the home cache under a sandbox, request an approved retry outside the sandbox before changing project configuration.
5. Retry the same Maven command outside the sandbox. Do not update Maven versions, delete caches, or change dependencies unless separately approved.

## Findings for this incident
- The requested packaging command was `./mvnw -B -DskipTests package --file pom.xml` from `microservice-demo/`.
- It failed before Maven startup with `FileNotFoundException` for `~/.m2/wrapper/dists/apache-maven-3.5.4-bin/.../apache-maven-3.5.4-bin.zip.part`.
- The initial sandbox attempt failed to create the wrapper `.zip.part`; rerunning the same packaging command outside the sandbox after approval downloaded Maven 3.5.4 and succeeded. The initial failure was sandbox access to the user Maven cache, not a project wrapper error.
- No Maven cache files have been removed and no project dependency or wrapper configuration was changed.

## Verification
For this incident, `./mvnw -B -DskipTests package --file pom.xml` completed successfully for all six modules; test execution was skipped (test sources were compiled where applicable). Maven 3.5.4 was downloaded to the configured user cache. No Maven cache files were removed and no project dependency or wrapper configuration was changed.
