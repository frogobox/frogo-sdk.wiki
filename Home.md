# Frogo SDK v4.0.2 Wiki

![Frogo SDK Android and Jetpack Compose Toolkit Banner](https://raw.githubusercontent.com/frogobox/frogo-sdk/master/docs/image/hero_banner.png)

> **Release:** `v4.0.2` (`versionCode 40002`) · **Android SDK:** `24–37` (Compile/Target `37.1`) · **Kotlin:** `2.5.0` · **Compose BOM:** `2026.12.00` · **Docs Site:** [frogobox.github.io/frogo-sdk](https://frogobox.github.io/frogo-sdk/)

**Frogo SDK** is a modular, production-grade Android and Kotlin development toolkit providing pure-Kotlin networking primitives, ViewBinding & UDF/MVI base classes, DataStore and SharedPreferences delegates, 70+ Material Design 3 Jetpack Compose components, and a built-in AI Agent Skill.

> [!TIP]
> Prefer a searchable documentation site with dark/light theme toggle? Visit the official [Frogo SDK GitHub Pages Documentation](https://frogobox.github.io/frogo-sdk/).

---

## Verified v4.0.2 Toolchain Baseline

| Component | Version |
| :--- | :--- |
| Frogo SDK | `4.0.2` (`40002`) |
| Min / Compile / Target SDK | Min `24` · Compile & Target `37` (minor `1`) |
| Android Gradle Plugin (AGP) | `9.5.3` |
| Kotlin / KSP | Kotlin `2.5.0` · KSP `2.3.15` |
| Jetpack Compose BOM | `2026.12.00` (Navigation Compose `2.10.2`) |
| Image Loaders | Coil `3.7.0` · Glide `5.0.10` · Glide Compose `1.0.0-beta11` |
| Networking & Serialization | OkHttp `5.5.1` · Retrofit `3.0.0` · Gson `2.15.0` |
| Async, DI & Persistence | Coroutines `1.11.0` · Hilt `2.61` · Room `2.8.5` · DataStore `1.3.0` |
| Testing | Robolectric `4.18.1` · JUnit `4.13.2` · MockK `1.14.13` |

---

## Module Matrix

| Module | Package Namespaces | Artifact Coordinate (JitPack) | Wiki Reference |
| :--- | :--- | :--- | :--- |
| `frogo-core` | `com.frogobox.coresdk` | `com.github.frogobox.frogo-sdk:frogo-core:4.0.2` | [Frogo Core](Frogo-Core) |
| `frogo-android` | `com.frogobox.sdk`, `com.frogobox.ui` | `com.github.frogobox.frogo-sdk:frogo-android:4.0.2` | [Base & UDF](Frogo-Android-Base-and-UDF) · [Data & Delegates](Frogo-Android-Data-and-Delegates) · [Utilities & Extensions](Frogo-Android-Utilities-and-Extensions) · [XML UI Kit](Frogo-Android-XML-UI-Kit) |
| `frogo-compose` | `com.frogobox.compose`, `com.frogobox.composeui` | `com.github.frogobox.frogo-sdk:frogo-compose:4.0.2` | [Architecture & Theme](Frogo-Compose-Architecture) · [Widgets](Frogo-Compose-Widgets) · [Templates](Frogo-Compose-Templates) · [Lists & Media](Frogo-Compose-Lists-and-Media) · [Animations & Loaders](Frogo-Compose-Animations-and-Loaders) |
| `build-logic` | `com.frogobox.sdk.buildlogic` | Included Gradle convention plugins | [Build-Logic Conventions](Build-Logic-Conventions) |

> [!NOTE]
> `frogo-compose` exposes `frogo-android` via `api(...)`, and `frogo-android` exposes `frogo-core` via `api(...)`. Depend only on the highest layer your application requires.

---

## Quick Navigation

### Guides
- [Getting Started](Getting-Started) — JitPack setup, Gradle Version Catalog, and quick verification
- [Architecture & UDF/MVI](Architecture) — Multi-module dependency graph and Unidirectional Data Flow patterns
- [Migration Guide (v3 → v4)](Migration-Guide-v4) — Breaking changes, ads removal, Coil 3, and Kotlin 2.5 migration
- [AI Agent Skill](AI-Agent-Skill) — Installing and using `skills/frogo-sdk` with AI coding assistants
- [Testing Guide](Testing-Guide) — `MainDispatcherRule`, `FakeDataStoreDelegates`, `FakePreferenceDelegates`, and Robolectric `4.18.1`
- [ProGuard & R8](ProGuard-and-R8) — Minimal consumer keep rules under AGP 9 R8 Full Mode

### Module API Reference
- [Frogo Core](Frogo-Core) — `FrogoApiClient`, `Resource`, `FrogoDataResponse`, `FrogoStateResponse`, `fetchAsFlow`
- [Frogo Android: Base & UDF](Frogo-Android-Base-and-UDF) — `FrogoApplication`, ViewBinding base classes, `FrogoStateViewModel`
- [Frogo Android: Data & Delegates](Frogo-Android-Data-and-Delegates) — `DataStoreDelegates`, `PreferenceDelegates`, `FrogoRepository`, `PiracyChecker`
- [Frogo Android: Utilities & Extensions](Frogo-Android-Utilities-and-Extensions) — Connectivity observer, `FrogoNotification`, `FLog`, built-in activities, 15+ extension files
- [Frogo Android: XML UI Kit](Frogo-Android-XML-UI-Kit) — `FrogoShimmerFrameLayout`, `ZoomImageView`, XML animations, `ParticleSystem`, 28 loading indicators
- [Frogo Compose: Architecture & Theme](Frogo-Compose-Architecture) — `FrogoComposeActivity`, `FrogoComposeStateViewModel`, `ObserveAsEvents`, `FrogoTheme`
- [Frogo Compose: Base Widgets](Frogo-Compose-Widgets) — 23 ready-to-use Material 3 base widgets
- [Frogo Compose: Material 3 Templates](Frogo-Compose-Templates) — 25+ AppBars, BottomSheets, Dialogs, Scaffolds, AdaptiveScaffold, Shimmer, Tabs
- [Frogo Compose: Lists & Media](Frogo-Compose-Lists-and-Media) — 17 Basic, Coil 3 (`3.7.0`), and Glide Compose (`1.0.0-beta11`) components
- [Frogo Compose: Animations & Loaders](Frogo-Compose-Animations-and-Loaders) — `frogoAnimationCompose`, `FrogoSingleAnimationCompose`, Fireworks canvas, and 28 loaders

### Build & Project
- [Build-Logic Conventions](Build-Logic-Conventions) — Internal Gradle convention plugins and `ProjectSetting`
- [Contributing](Contributing) — Local setup, Zero Warning Suppression policy, and PR workflow
- [Changelog](Changelog) — Release history through `v4.0.2`

---

## Jetpack Compose UI Preview

![Frogo Compose Material Design 3 UI Showcase](https://raw.githubusercontent.com/frogobox/frogo-sdk/master/docs/image/compose_ui_mockup.png)

Explore the full Jetpack Compose kit starting with [Frogo Compose Architecture](Frogo-Compose-Architecture) and [Frogo Compose Widgets](Frogo-Compose-Widgets).
