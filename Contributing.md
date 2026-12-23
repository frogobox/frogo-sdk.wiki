# Contributing to Frogo SDK

Local development workflow, coding standards, documentation updates, and pull request verification requirements for Frogo SDK contributors.

> **Repository:** [github.com/frogobox/frogo-sdk](https://github.com/frogobox/frogo-sdk) · **License:** Apache 2.0 · **Docs Mirror:** [View on GitHub Pages](https://frogobox.github.io/frogo-sdk/contributing)

---

## Local Development Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/frogobox/frogo-sdk.git
   cd frogo-sdk
   ```
2. Ensure **JDK 17** and Android SDK **37** (minor `1`) are installed.
3. Verify the baseline Android build and unit test suite:
   ```bash
   ./gradlew assembleDebug
   ./gradlew testDebugUnitTest
   ./gradlew lintDebug
   ```

---

## Mandatory Engineering Standards

### 1. Zero Warning Suppression Policy
- **Strictly Prohibited:** Do not silence deprecation warnings with Kotlin/Java suppression annotations or lint ignores.
- **Always Migrate:** Refactor deprecated Android, Jetpack Compose, or Kotlin APIs to official modern replacements (e.g., `androidx.activity.enableEdgeToEdge`, `OnBackPressedCallback`, Coil 3 `coil3.compose.AsyncImage`, `FrogoTheme`).
- Note that `frogo-android` compiles Java sources with `-Xlint:deprecation` and all Android convention plugins enable `lint { abortOnError = true; checkReleaseBuilds = true }`.

### 2. Version Catalog Discipline
- Declare all dependency versions and plugin coordinates in `gradle/libs.versions.toml`.
- Do not hardcode version strings inside module `build.gradle.kts` files.

### 3. Clean R8 Consumer Rules
- Never add package-wide wildcard keep rules (`-keep class com.frogobox.**`) to `consumer-rules.pro`.
- Only add narrow keep rules when reflection or AIDL explicitly requires them, and verify release minification still passes.

### 4. Testing Expectations
- Add fast JVM unit tests using `MainDispatcherRule`, `FakeDataStoreDelegates`, `FakePreferenceDelegates`, or `MockWebServer` for new logic.
- Use Robolectric (`4.18.1`) only when testing Android framework classes.

---

## Documentation & Wiki Maintenance

Frogo SDK keeps documentation in two isolated places without affecting Android Gradle builds:

| Surface | Location | Verification Command |
| :--- | :--- | :--- |
| **GitHub Pages (VitePress)** | `docs/` (isolated `docs/package.json`) | `cd docs && npm ci && npm run docs:build` |
| **GitHub Wiki (Pure GFM)** | `wiki/` | `.\scripts\sync-wiki.ps1 -DryRun` |

> [!IMPORTANT]
> Keep `wiki/*.md` 100% pure GitHub Flavored Markdown (GFM). Do not use VitePress-only directives (`::: tip`, `::: code-group`, YAML frontmatter, or `/guide/...` root paths) inside `wiki/`.

---

## Pull Request Checklist

- [ ] Code adheres to Zero Warning Suppression Policy and `libs.versions.toml` catalog rules.
- [ ] `./gradlew assembleDebug` succeeds.
- [ ] `./gradlew testDebugUnitTest` passes with 0 failures.
- [ ] `./gradlew lintDebug` passes with 0 errors.
- [ ] Public API changes are documented in both `docs/` and `wiki/`.
- [ ] Commit messages follow Conventional Commits (`feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`).

---

## Related Pages

- [Architecture & UDF/MVI](Architecture)
- [Build-Logic Conventions](Build-Logic-Conventions)
- [Testing Guide](Testing-Guide)
- [Changelog](Changelog)
