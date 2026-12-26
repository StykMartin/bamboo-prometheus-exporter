# Contributing

Thanks for your interest in improving the Prometheus exporter for Bamboo.

## Prerequisites

- Java 21 (Java 25 to run or compile against Bamboo 13)
- Atlassian Plugin SDK — see `setup-atlassian-sdk.sh` for a one-shot installer

## Build and test

```sh
atlas-mvn clean verify
```

To run a Bamboo instance with the plugin loaded:

```sh
atlas-debug
```

This starts Bamboo 12, which does not run on Java 25. To try the plugin on Bamboo 13, switch to Java 25 and run:

```sh
atlas-debug -Dbamboo.run.version=13.0.3
```

The plugin is still compiled against Bamboo 12, so the same jar works on both versions.

## Code style

Formatting is enforced by Spotless. Before opening a PR:

```sh
atlas-mvn spotless:apply
```

## Pull requests

- Keep changes focused; one concern per PR.
- Use [Conventional Commits](https://www.conventionalcommits.org/) for commit messages (`feat:`, `fix:`, `chore:`, …).
- Make sure `atlas-mvn verify` passes locally.

## Releasing

Releases are cut by maintainers from an up-to-date `master`, on Java 21:

```sh
atlas-mvn release:prepare -DreleaseVersion=X.Y.Z -DdevelopmentVersion=X.Y.Z-SNAPSHOT
```

This runs the build, commits the versions, and pushes `master` and the `vX.Y.Z` tag. The tag starts the release workflow, which publishes the jar on GitHub. `release:perform` is not needed.

## Reporting issues

Open an issue at https://github.com/StykMartin/bamboo-prometheus-exporter/issues with the Bamboo version, plugin version, and steps to reproduce.
