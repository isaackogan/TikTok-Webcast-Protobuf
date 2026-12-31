# tiktok-live-proto (JVM)

Multi-module Gradle build that publishes two artifacts to Maven Central:

| Module | Artifact | Purpose |
|---|---|---|
| `:tiktok-live-proto` | `com.eulerstream:tiktok-live-proto` | Java emit from the slim protos via Square Wire. Importable from Java *and* Kotlin. |
| `:tiktok-live-proto-kotlin` | `com.eulerstream:tiktok-live-proto-kotlin` | Kotlin extensions that depend on the Java module — DSL builders, coroutine helpers, etc. |

## Layout

```
targets/jvm/
├── settings.gradle.kts          # multi-module declaration
├── build.gradle.kts             # shared config (publishing repo, toolchain)
├── gradle.properties            # group + version (single source of truth)
├── gradlew, gradle/wrapper/...  # Gradle 9.1 wrapper
├── scripts/prepare_protos.py    # stages the slim protos for Wire
├── tiktok-live-proto/
│   ├── build.gradle.kts         # Wire java {} emit
│   └── src/generated/java/...   # generated, committed
└── tiktok-live-proto-kotlin/
    ├── build.gradle.kts         # depends on :tiktok-live-proto
    └── src/main/kotlin/...      # extensions
```

## Java packages produced

| Schema | Java package |
|---|---|
| v1 | `com.eulerstream.webcast.v1.*` |
| v2 | `com.eulerstream.webcast.v2.*` |
| v3 (proto pkg `webcast.im`) | `com.eulerstream.webcast.v3.webcast.im.*` |
| ... | ... |

## Build

```sh
./gradlew build           # both modules
```

Requires Python 3.10+ on `PATH` (for the proto staging step). Java toolchain
17 is auto-provisioned by the foojay resolver.

## Publish

Run the `release-jvm.yml` workflow. It bumps the version in `gradle.properties`
and publishes both modules to Maven Central:

```sh
./gradlew publishAggregationToCentralPortal
```

That reads `MAVEN_CENTRAL_USERNAME`, `MAVEN_CENTRAL_PASSWORD`,
`MAVEN_GPG_PRIVATE_KEY` and `MAVEN_GPG_PASSPHRASE` from the environment, which CI
populates from GitHub secrets. Without a GPG key the artifacts are not signed,
and Maven Central refuses unsigned ones.
