# Red Hat HI OpenJDK and Renovate's Java LTS preset

## Current behavior

The Java LTS preset does not match the fully qualified image name in either Dockerfile stage. If the registry offers both LTS and newer non-LTS releases, Renovate can propose a non-LTS major update.

## Expected behavior

With major-only tags for Java 25 and 26, the newest eligible update from `21` should be `25`, not `26`. From `21-builder`, it should be `25-builder`, not `26-builder`. The LTS filter should also work for the alternate image name `registry.redhat.io/hi/openjdk`.

## Reproduce

With the Renovate CLI installed:

```sh
git clone --single-branch --depth 1 --branch repro/hi-openjdk-java-lts https://github.com/eugene-harold-krabs/renovate.git hi-openjdk-repro
cd hi-openjdk-repro
LOG_LEVEL=debug renovate --platform=local --dry-run=lookup
```

Inspect the Dockerfile dependencies and the update candidates. The actual proposals depend on the tags the registry publishes at the time of the run. To exercise the alternate image name, replace `registry.access.redhat.com` with `registry.redhat.io` in the Dockerfile and repeat with the necessary registry access.
