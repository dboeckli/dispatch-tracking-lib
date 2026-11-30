# Dispatch-Tracking-Lib

[![Maven Build](https://github.com/dboeckli/dispatch-tracking-lib/actions/workflows/maven-build.yml/badge.svg)](https://github.com/dboeckli/dispatch-tracking-lib/actions/workflows/maven-build.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=dboeckli_dispatch-tracking-lib&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=dboeckli_dispatch-tracking-lib)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=dboeckli_dispatch-tracking-lib&metric=coverage)](https://sonarcloud.io/summary/new_code?id=dboeckli_dispatch-tracking-lib)
[![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=dboeckli_dispatch-tracking-lib&metric=sqale_rating)](https://sonarcloud.io/summary/new_code?id=dboeckli_dispatch-tracking-lib)
[![Reliability Rating](https://sonarcloud.io/api/project_badges/measure?project=dboeckli_dispatch-tracking-lib&metric=reliability_rating)](https://sonarcloud.io/summary/new_code?id=dboeckli_dispatch-tracking-lib)
[![Security Rating](https://sonarcloud.io/api/project_badges/measure?project=dboeckli_dispatch-tracking-lib&metric=security_rating)](https://sonarcloud.io/summary/new_code?id=dboeckli_dispatch-tracking-lib)

This is a library project for dispatch and tracking projects. It provides the messaging DTOs and
events (`OrderCreated`, `OrderDispatched`, `DispatchPreparing`, `DispatchCompleted`,
`TrackingStatusUpdated`, `TrackingStatus`) in the package `dev.lydtech.message`. The downstream
Spring Boot apps [`dboeckli/dispatch`](https://github.com/dboeckli/dispatch) and
[`dboeckli/tracking`](https://github.com/dboeckli/tracking) consume this jar as a Maven dependency
from GitHub Packages.

The module is built on Java 25 with Maven (`./mvnw`). Build and test commands, the required toolchain,
and the enforced formatting (spring-javaformat + spotless) are documented in
[`AGENTS.md`](AGENTS.md).

## Sandbox (local dev environment)

The sandbox is provisioned by the opencode-sandbox-kit and runs as a Docker container. It mounts this
repo, starts the agent, and connects the IntelliJ MCP server.

Allow the kit sources (GitHub / Codeberg, without cloning):

```powershell
sbx settings set kit.allowedSources --% "[\"docker.io/\",\"github.com/dboeckli/\",\"codeberg.org/dboeckli/\"]"
```

Start a new sandbox:

```powershell
sbx run docker.io/domboeckli/sbx-opencode:latest `
    --skills=off `
    --static-mcp idea,k8s,docker `
    . `
    "C:\development\maven-repo:ro"
```

## Credits

Many thanks to **John Thompson** ([@springframeworkguru](https://github.com/springframeworkguru), [springframework.guru](https://springframework.guru))
for his excellent Spring Framework / Spring Boot courses on Udemy.
