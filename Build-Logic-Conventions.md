# Build-Logic Conventions (`build-logic`)

Internal Gradle composite build (`build-logic/convention`) standardizing SDK versions, AGP `9.5.3`, Kotlin `2.5.0`, JVM `17`, Compose, unit testing, and Maven/JitPack publishing across every module in Frogo SDK.

> **Group:** `com.frogobox.sdk.buildlogic` · **Path:** `build-logic/convention/` · **Docs Mirror:** [View on GitHub Pages](https://frogobox.github.io/frogo-sdk/reference/build-logic)

---

## Registered Convention Plugins

| Plugin ID | Implementation Class | Applied To | What It Configures |
| :--- | :--- | :--- | :--- |
| `frogo.jvm.library` | `JvmLibraryConventionPlugin` | `:frogo-core` | Applies `java-library` + `org.jetbrains.kotlin.jvm`, JVM target `17`, `withSourcesJar()`, `-opt-in=kotlin.RequiresOptIn`. |
| `frogo.android.library` | `AndroidLibraryConventionPlugin` | `:frogo-android`, `:frogo-compose` | Applies `com.android.library`, `compileSdk = 37` (minor `1`), `minSdk = 24`, `consumerProguardFile("consumer-rules.pro")`, `singleVariant("release") { withSourcesJar() }`, `buildConfig = true`, `resValues = true`, JVM `17`, Lint `abortOnError = true` & `checkReleaseBuilds = true`, unit test resources + `systemProperty("robolectric.sdk", "34")`. |
| `frogo.android.application` | `AndroidApplicationConventionPlugin` | `:app` | Applies `com.android.application`, `compileSdk = 37` (minor `1`), `minSdk = 24`, `targetSdk = 37`, `buildConfig = true`, `resValues = true`, `viewBinding = true`, JVM `17`, unit test Android resources, strict Lint (`abortOnError = true`). |
| `frogo.android.compose` | `AndroidComposeConventionPlugin` | `:frogo-compose`, `:app` | Applies `org.jetbrains.kotlin.plugin.compose` and enables `buildFeatures.compose = true` on either `LibraryExtension` or `ApplicationExtension`. |
| `frogo.maven.publish` | `MavenPublishConventionPlugin` | `:frogo-core`, `:frogo-android`, `:frogo-compose` | Applies `maven-publish` and registers the JitPack repository (`https://jitpack.io`). |

---

## Centralized Constants (`ProjectSetting.kt`)

All version numbers, SDK levels, and package IDs originate from a single source of truth at `build-logic/convention/src/main/kotlin/ProjectSetting.kt`:

| Constant | v4.0.2 Value |
| :--- | :--- |
| `VERSION_MAJOR` / `VERSION_MINOR` / `VERSION_PATCH` | `4` / `0` / `2` |
| `PROJECT_VERSION_NAME` | `"4.0.2"` |
| `PROJECT_VERSION_CODE` | `40002` |
| `PROJECT_MIN_SDK` | `24` |
| `PROJECT_COMPILE_SDK` / `PROJECT_COMPILE_SDK_MINOR` | `37` / `1` |
| `PROJECT_TARGET_SDK` | `37` |
| `PROJECT_LIB_ID_CORE_SDK` / `MODULE_NAME_CORE_SDK` | `"com.frogobox.coresdk"` / `"frogo-core"` |
| `PROJECT_LIB_ID_SDK` / `MODULE_NAME_SDK` | `"com.frogobox.sdk"` / `"frogo-android"` |
| `PROJECT_LIB_ID_COMPOSE` / `MODULE_NAME_COMPOSE` | `"com.frogobox.compose"` / `"frogo-compose"` |
| `PROJECT_APP_ID` | `"com.frogobox.app"` |

Signing credentials for release builds are read strictly from environment variables (`FROGO_KEYSTORE_FILE`, `FROGO_STORE_PASSWORD`, `FROGO_KEY_ALIAS`, `FROGO_KEY_PASSWORD`)—never hardcoded in version control.

---

## Module Usage Example (`frogo-compose/build.gradle.kts`)

```kotlin
plugins {
    id("frogo.android.library")
    id("frogo.android.compose")
    id("frogo.maven.publish")
}

android {
    namespace = "com.frogobox.compose"
    buildFeatures {
        buildConfig = true
    }
}
```

---

## Related Pages

- [Architecture & UDF/MVI](Architecture)
- [Testing Guide](Testing-Guide)
- [ProGuard & R8](ProGuard-and-R8)
- [Contributing](Contributing)
