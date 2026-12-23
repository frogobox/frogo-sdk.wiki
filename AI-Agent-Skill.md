# AI Agent Skill

Install and use the built-in `skills/frogo-sdk` Agent Skill so AI coding assistants generate accurate Frogo SDK `v4.0.2` Kotlin and Jetpack Compose code without hallucinated packages or deprecated APIs.

> **Skill Path:** `skills/frogo-sdk/SKILL.md` · **Mirror:** `.agents/skills/frogo-sdk/SKILL.md` · **Docs Mirror:** [View on GitHub Pages](https://frogobox.github.io/frogo-sdk/guide/ai-agent-skill)

---

## Supported AI Coding Agents

The Frogo SDK skill bundle follows the standard `SKILL.md` agent skill specification and works with:
- **Antigravity**
- **Claude Code**
- **Gemini CLI**
- **Cursor**
- **GitHub Copilot**
- **OpenAI Codex / Windsurf / Devin**

---

## What Is Included in `skills/frogo-sdk/`

| File | Purpose |
| :--- | :--- |
| `skills/frogo-sdk/SKILL.md` | Master skill entrypoint with architecture rules, setup steps, and guardrail policies |
| `skills/frogo-sdk/references/compose-ui-reference.md` | Jetpack Compose Material 3 widgets, templates, Coil 3 & Glide lists, animations, fireworks, and loaders |
| `skills/frogo-sdk/references/core-android-reference.md` | `frogo-android` ViewBinding base classes, UDF ViewModel, delegates, and Kotlin extensions |
| `skills/frogo-sdk/templates/libs.versions.toml` | Ready-to-copy Gradle Version Catalog template |
| `skills/frogo-sdk/templates/settings.gradle.kts` | JitPack repository setup snippet |
| `skills/frogo-sdk/templates/FrogoComposeActivityTemplate.kt` | Edge-to-Edge Compose activity + UDF ViewModel starter |
| `.agents/skills.json` | Machine-readable skill discovery manifest |

---

## Installation

### Windows (PowerShell)

#### Global Installation (Available Across All Projects)
```powershell
.\scripts\install-skill.ps1 -Global
```

#### Project-Specific Installation
```powershell
.\scripts\install-skill.ps1 -TargetProject "d:\AndroidProject\MyOtherApp"
```

### Linux / macOS / WSL (Bash)

```bash
# Project-specific installation
./scripts/install-skill.sh -t /path/to/my-other-app
```

> [!TIP]
> When working inside the `frogo-sdk` repository itself, agents automatically discover `AGENTS.md` and `.agents/skills/frogo-sdk/SKILL.md` with zero extra installation.

---

## Verified v4.0.2 Import Guardrails for AI Agents

Always verify that generated code uses these exact v4.0.2 namespaces and versions:

| Concept | Exact v4.0.2 Package / Symbol | Avoid (Stale / Hallucinated) |
| :--- | :--- | :--- |
| Networking & Core SDK | `com.frogobox.coresdk.source.FrogoApiClient`, `Resource`, `fetchAsFlow` | `com.frogobox.coreutil.*` |
| Compose Base Activity | `com.frogobox.compose.view.FrogoComposeActivity` | — |
| Compose UDF ViewModel | `com.frogobox.compose.view.FrogoComposeStateViewModel` | `com.frogobox.compose.viewmodel.*` |
| Lifecycle-Safe Effect Collector | `com.frogobox.compose.util.ObserveAsEvents` | Raw `LaunchedEffect` collecting without `repeatOnLifecycle` |
| Material 3 Theme | `com.frogobox.composeui.theme.FrogoTheme` | Deprecated `MyApplicationTheme` |
| Base Compose Widgets | `com.frogobox.composeui.widget.*` (flat package) | Nested widget sub-packages |
| Fireworks Click Modifier | `com.frogobox.composeui.ext.frogoClickWithFireworksCompose` | `com.frogobox.composeui.fireworks.frogoClickWithFireworksCompose` |
| Coil 3 Image Loading | `coil3.compose.AsyncImage`, `coil3.request.ImageRequest` | `coil.compose.AsyncImage` (Coil 2) |
| Advertising Modules | Removed in v4.0.0+ | `frogo-ads-admob`, `frogo-ads-unity`, `frogo-ext-ads` |

> [!IMPORTANT]
> **Zero Warning Suppression Policy:** Agents must never emit deprecation suppression annotations in Kotlin or Java code. Always migrate to the modern API (`enableEdgeToEdge`, `OnBackPressedCallback`, Coil 3, `FrogoTheme`).

---

## Example Prompts for Your AI Assistant

1. **Scaffold a UDF Compose Screen**
   > "Create a `CatalogActivity` extending `FrogoComposeActivity` with a `CatalogViewModel` extending `FrogoComposeStateViewModel` from `com.frogobox.compose.view`, collecting `uiEffect` via `ObserveAsEvents` and rendering a `FrogoCoilLazyColumn` inside `FrogoAdaptiveScaffold`."

2. **Add Coroutine API Networking**
   > "Create a Retrofit service using `FrogoApiClient.create<ProductApi>(baseUrl, isDebug = BuildConfig.DEBUG)` from `com.frogobox.coresdk.source` and expose results via `fetchAsFlow` emitting `Resource<List<Product>?>`."

3. **Write Fast ViewModel Unit Tests**
   > "Write JUnit tests for `SettingsViewModel` using `MainDispatcherRule` and `FakeDataStoreDelegates` from `com.frogobox.sdk.test` with no Robolectric or disk I/O."

---

## Related Pages

- [Getting Started](Getting-Started)
- [Architecture & UDF/MVI](Architecture)
- [Testing Guide](Testing-Guide)
- [Contributing](Contributing)
