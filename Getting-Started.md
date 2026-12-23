# Getting Started

Install Frogo SDK `v4.0.2` via JitPack and configure your Android or pure-Kotlin project in minutes.

> **Version:** `4.0.2` · **Min SDK:** `24` · **Compile/Target SDK:** `37` · **Docs Mirror:** [View on GitHub Pages](https://frogobox.github.io/frogo-sdk/guide/getting-started)

---

## Prerequisites

| Requirement | Minimum / Recommended |
| :--- | :--- |
| JDK | Java `17` |
| Android Gradle Plugin | `9.5.3` |
| Kotlin | `2.5.0` (with Compose Compiler plugin for `frogo-compose`) |
| Android `minSdk` | `24` (Android 7.0) |
| Android `compileSdk` / `targetSdk` | `37` (minor API level `1`) |

---

## Step 1: Add the JitPack Repository

Add `https://jitpack.io` to `dependencyResolutionManagement` in your project's `settings.gradle.kts`:

```kotlin
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
        maven("https://jitpack.io")
    }
}
```

---

## Step 2: Add Frogo SDK Dependencies

Choose the module that matches your project layer:

| Artifact | Includes Transitively | Best For |
| :--- | :--- | :--- |
| `frogo-compose` | `frogo-android`, `frogo-core`, Compose BOM `2026.12.00`, Coil `3.7.0`, Glide Compose `1.0.0-beta11` | Jetpack Compose apps & hybrid Compose/XML apps |
| `frogo-android` | `frogo-core`, AndroidX AppCompat/ViewBinding/DataStore/Room, Glide `5.0.10` | XML / ViewBinding apps & Android core architecture |
| `frogo-core` | OkHttp `5.5.1`, Retrofit `3.0.0`, Gson `2.15.0`, Coroutines Core `1.11.0` | Pure JVM/Kotlin modules or shared networking layers |

#### Recommended: Gradle Version Catalog (`gradle/libs.versions.toml`)

```toml
[versions]
frogoSdk = "4.0.2"

[libraries]
frogo-core = { group = "com.github.frogobox.frogo-sdk", name = "frogo-core", version.ref = "frogoSdk" }
frogo-android = { group = "com.github.frogobox.frogo-sdk", name = "frogo-android", version.ref = "frogoSdk" }
frogo-compose = { group = "com.github.frogobox.frogo-sdk", name = "frogo-compose", version.ref = "frogoSdk" }
```

Then in your module's `build.gradle.kts`:

```kotlin
dependencies {
    // Full Jetpack Compose + Android + Core stack
    implementation(libs.frogo.compose)

    // Or XML / Android core only (without Compose):
    // implementation(libs.frogo.android)

    // Or pure Kotlin networking core only:
    // implementation(libs.frogo.core)
}
```

#### Direct Coordinates (`build.gradle.kts`)

```kotlin
dependencies {
    implementation("com.github.frogobox.frogo-sdk:frogo-compose:4.0.2")
    // Or pick individual lower modules:
    // implementation("com.github.frogobox.frogo-sdk:frogo-android:4.0.2")
    // implementation("com.github.frogobox.frogo-sdk:frogo-core:4.0.2")
}
```

> [!TIP]
> Because `frogo-compose` declares `api(project(":frogo-android"))` and `frogo-android` declares `api(project(":frogo-core"))`, adding `frogo-compose` alone makes all three module namespaces available without duplicating dependencies.

---

## Step 3: Verify Your Setup

### Option A: Minimal Edge-to-Edge Compose Activity (`frogo-compose`)

```kotlin
package com.example.app

import androidx.compose.foundation.layout.padding
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import com.frogobox.compose.view.FrogoComposeActivity
import com.frogobox.composeui.template.appbar.FrogoTopAppBar
import com.frogobox.composeui.template.scaffold.FrogoScaffold
import com.frogobox.composeui.theme.FrogoTheme

class MainActivity : FrogoComposeActivity() {

    @Composable
    override fun SetupCompose() {
        FrogoTheme {
            FrogoScaffold(
                topBar = { FrogoTopAppBar(title = "Frogo SDK v4.0.2") }
            ) { innerPadding ->
                Text(
                    text = "Edge-to-Edge Compose Ready",
                    modifier = Modifier.padding(innerPadding).padding(16.dp)
                )
            }
        }
    }
}
```

### Option B: Minimal ViewBinding Activity (`frogo-android`)

```kotlin
package com.example.app

import android.os.Bundle
import com.example.app.databinding.ActivityMainBinding
import com.frogobox.sdk.ext.showToast
import com.frogobox.sdk.view.FrogoBindActivity

class MainActivity : FrogoBindActivity<ActivityMainBinding>() {

    override fun setupViewBinding(): ActivityMainBinding =
        ActivityMainBinding.inflate(layoutInflater)

    override fun onCreateExt(savedInstanceState: Bundle?) {
        super.onCreateExt(savedInstanceState)
        showToast("Frogo Android Ready")
    }
}
```

---

## Step 4: Run Local Verification Commands

```bash
./gradlew assembleDebug
./gradlew testDebugUnitTest
./gradlew lintDebug
```

> [!IMPORTANT]
> Enable `viewBinding = true` in your app module if extending `FrogoBindActivity`, `FrogoBindFragment`, or `FrogoBindBottomSheet`. Enable the Kotlin Compose Compiler plugin (`org.jetbrains.kotlin.plugin.compose`) if using `frogo-compose`.

---

## Related Pages

- [Architecture & UDF/MVI](Architecture)
- [Migration Guide (v3 → v4)](Migration-Guide-v4)
- [Frogo Core](Frogo-Core)
- [Frogo Compose: Architecture & Theme](Frogo-Compose-Architecture)
- [AI Agent Skill](AI-Agent-Skill)
