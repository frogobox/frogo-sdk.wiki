# Changelog

Notable release milestones for Frogo SDK through `v4.0.2`.

> **Latest Stable Release:** `4.0.2` (`versionCode 40002`) · **Docs Mirror:** [View on GitHub Pages](https://frogobox.github.io/frogo-sdk/changelog)

---

## `v4.0.2` (Current Release)

### Toolchain & Dependency Upgrades
- Upgraded **AGP** to `9.5.3`, **Kotlin** to `2.5.0`, and **KSP** to `2.3.15`.
- Targeting **Android SDK 37** (minor API level `1`) with `minSdk = 24` and JVM `17`.
- Upgraded **Jetpack Compose BOM** to `2026.12.00` and **Navigation Compose** to `2.10.2`.
- Upgraded **Coil** to `3.7.0`, **Glide** to `5.0.10`, and **Glide Compose** to `1.0.0-beta11`.
- Upgraded **Hilt** (`2.61`), **Kotlinx Coroutines** (`1.11.0`), **OkHttp / MockWebServer** (`5.5.1`), **Retrofit** (`3.0.0`), **Gson** (`2.15.0`), **Room** (`2.8.5`), **DataStore** (`1.3.0`), **Robolectric** (`4.18.1`), and **MockK** (`1.14.13`).

### Documentation & Developer Experience
- Launched full searchable VitePress documentation site for GitHub Pages (`docs/`) and standalone pure-GFM GitHub Wiki suite (`wiki/`) with automated GitHub Actions sync.
- Aligned all documentation and module descriptions with exact v4.0.2 namespaces (`com.frogobox.coresdk`, `com.frogobox.sdk` / `com.frogobox.ui`, `com.frogobox.compose` / `com.frogobox.composeui`).
- Refined minimal R8 Full Mode consumer ProGuard rules in `frogo-android/consumer-rules.pro` and `frogo-compose/consumer-rules.pro`.

---

## `v4.0.1`

### Highlights
- Stabilized `build-logic` Gradle convention plugins (`frogo.jvm.library`, `frogo.android.library`, `frogo.android.application`, `frogo.android.compose`, `frogo.maven.publish`).
- Published native AI Agent Skill bundle (`skills/frogo-sdk`, `.agents/skills/frogo-sdk`, and cross-platform installer scripts).
- Standardized unit test suite with `MainDispatcherRule`, `FakeDataStoreDelegates`, and `FakePreferenceDelegates`.

---

## `v4.0.0` (Major Architecture Consolidation)

### Breaking Changes
- **Removed Advertising Modules:** Dropped `frogo-ads-admob`, `frogo-ads-unity`, and `frogo-ext-ads` to focus Frogo SDK strictly on Android architecture and Jetpack Compose UI.
- **Consolidated Multi-Module Architecture:** Unified the SDK into three clean layers: `frogo-core`, `frogo-android`, and `frogo-compose`.
- **100% Kotlin Modernization:** Converted legacy Java classes and Shimmer components (`FrogoShimmer`, `FrogoShimmerDrawable`, `FrogoShimmerFrameLayout`) to idiomatic Kotlin.
- **Jetpack Compose Material 3 Suite:** Introduced `FrogoComposeActivity`, `FrogoComponentActivity`, `FrogoComposeNavActivity`, `FrogoComposeStateViewModel`, `ObserveAsEvents`, `FrogoTheme`, 23 base widgets, 25+ Material 3 templates (including `FrogoAdaptiveScaffold`), 17 Basic / Coil 3 / Glide Compose list components, native Compose animations, Fireworks particle canvas, and Compose Canvas loading indicators.
- **Modern AndroidX Compliance:** Migrated to `enableEdgeToEdge()`, `OnBackPressedCallback`, and Coil 3 under a strict Zero Warning Suppression Policy.

---

## `v3.x` (Legacy)

Legacy multi-repo / multi-module era including XML helpers, RecyclerView adapters, and bundled AdMob/Unity ads extensions. See [Migration Guide (v3 → v4)](Migration-Guide-v4) for upgrading to `v4.0.2`.

---

## Related Pages

- [Getting Started](Getting-Started)
- [Migration Guide (v3 → v4)](Migration-Guide-v4)
- [Architecture & UDF/MVI](Architecture)
- [Contributing](Contributing)
