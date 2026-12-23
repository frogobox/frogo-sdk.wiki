# Migration Guide (v3 → v4)

Upgrade existing Android applications from Frogo SDK `v3.x` to `v4.0.2` cleanly with zero warning suppression.

> **Target Version:** `4.0.2` · **Toolchain:** AGP `9.5.3` · Kotlin `2.5.0` · Target SDK `37` · **Docs Mirror:** [View on GitHub Pages](https://frogobox.github.io/frogo-sdk/guide/migration-v4)

---

## Summary of Breaking Changes in v4.x

| Area | v3.x Behavior | v4.0.2 Replacement |
| :--- | :--- | :--- |
| **Advertising Modules** | `frogo-ads-admob`, `frogo-ads-unity`, `frogo-ext-ads` bundled | **Removed** in v4.0.0. Integrate Google Mobile Ads SDK or Unity Ads directly in your app module. |
| **Module Structure** | Fragmented sub-modules (`frogo-sdk`, `frogo-ui`, `frogo-recycler-view`, etc.) | Consolidated into 3 modules: `frogo-core`, `frogo-android`, `frogo-compose`. |
| **Toolchain & SDK** | Lower AGP/Kotlin/Target SDK | AGP `9.5.3`, Kotlin `2.5.0`, KSP `2.3.15`, Min SDK `24`, Compile/Target SDK `37` (minor `1`), JVM `17`. |
| **Image Loading (Compose)** | Coil 2 (`coil.compose.*`) | Coil `3.7.0` (`coil3.compose.AsyncImage`, `coil3.request.ImageRequest`) + `coil-network-okhttp` and Glide Compose `1.0.0-beta11`. |
| **Shimmer & Core Views** | Legacy Java classes | 100% idiomatic Kotlin (`FrogoShimmer`, `FrogoShimmerDrawable`, `FrogoShimmerFrameLayout`). |
| **Compose Theme Name** | `MyApplicationTheme` | `FrogoTheme` (or alias `FrogoComposeTheme`). `MyApplicationTheme` is deprecated. |
| **Edge-to-Edge & Back Handling** | Legacy system UI flags & `onBackPressed()` overrides | `androidx.activity.enableEdgeToEdge()` and `OnBackPressedCallback` via `FrogoActivity` / `FrogoComposeActivity`. |
| **R8 / ProGuard Rules** | Blanket `-keep class com.frogobox.**` wildcards | Minimal consumer rules preserving only reflection-instantiated loading indicators and AIDL licensing interfaces. |

---

## Step-by-Step Upgrade Checklist

### 1. Update Gradle Coordinates (`libs.versions.toml`)

Replace legacy v3 artifacts with the consolidated v4.0.2 coordinates:

```toml
[versions]
agp = "9.5.3"
kotlin = "2.5.0"
ksp = "2.3.15"
frogoSdk = "4.0.2"

[libraries]
frogo-core = { group = "com.github.frogobox.frogo-sdk", name = "frogo-core", version.ref = "frogoSdk" }
frogo-android = { group = "com.github.frogobox.frogo-sdk", name = "frogo-android", version.ref = "frogoSdk" }
frogo-compose = { group = "com.github.frogobox.frogo-sdk", name = "frogo-compose", version.ref = "frogoSdk" }
```

### 2. Remove Legacy Ad Dependencies & Overrides

In `v4.0.0+`, Frogo SDK is strictly an Android architecture and Jetpack Compose UI toolkit.
- Remove `frogo-ads-admob`, `frogo-ads-unity`, and `frogo-ext-ads` from `build.gradle.kts`.
- Remove any imports under `com.frogobox.admob.*` or `com.frogobox.unityads.*`.
- If your app requires monetization, add official `com.google.android.gms:play-services-ads` (or Google Mobile Ads Next-Gen) directly in your app module.

> [!NOTE]
> `FrogoActivity` and `FrogoComposeActivity` retain the empty `open fun setupMonetized() {}` lifecycle hook so existing subclasses compile cleanly while letting you plug in your own ad SDK initialization.

### 3. Migrate Image Loading to Coil 3

Update all Coil 2 imports to Coil 3 (`3.7.0`):

```kotlin
// Before (Coil 2 - Do NOT use)
// import coil.compose.AsyncImage
// import coil.request.ImageRequest

// After (Coil 3 - Verified v4.0.2)
import coil3.compose.AsyncImage
import coil3.request.ImageRequest
import coil3.request.crossfade
```

Or use Frogo's ready-made wrappers from `com.frogobox.composeui.list.coil`:
- `FrogoCoilImage`
- `FrogoCoilListItem`
- `FrogoCoilLazyColumn`, `FrogoCoilLazyRow`, `FrogoCoilLazyVerticalGrid`

### 4. Verify Exact v4.0.2 Package Namespaces

| Component | Exact v4.0.2 Package | Common Mistake to Avoid |
| :--- | :--- | :--- |
| `FrogoApiClient`, `Resource`, `fetchAsFlow` | `com.frogobox.coresdk.*` | Do NOT use `com.frogobox.coreutil.*` |
| `FrogoComposeActivity`, `FrogoComposeStateViewModel` | `com.frogobox.compose.view.*` | Do NOT use `com.frogobox.compose.viewmodel.*` |
| `ObserveAsEvents` | `com.frogobox.compose.util.ObserveAsEvents` | — |
| `FrogoButton`, `FrogoCard`, `FrogoLoadingIndicator` | `com.frogobox.composeui.widget.*` | Flat package (no sub-folders) |
| `frogoClickWithFireworksCompose` | `com.frogobox.composeui.ext.frogoClickWithFireworksCompose` | Not in `composeui.fireworks` |
| `FrogoTheme` | `com.frogobox.composeui.theme.FrogoTheme` | Replace deprecated `MyApplicationTheme` |

### 5. Migrate from Legacy Callbacks to Coroutine `Flow` & UDF ViewModels

If you used `Call<T>.doApiRequest(...)` with XML `LiveData`, consider migrating incrementally to `fetchAsFlow` + `FrogoStateViewModel` (XML) or `FrogoComposeStateViewModel` (Compose):

```kotlin
// Legacy callback style (still supported in frogo-core)
apiService.getItems().doApiRequest(object : FrogoDataResponse<List<Item>> {
    override fun onShowProgress() {}
    override fun onHideProgress() {}
    override fun onFinish() {}
    override fun onSuccess(data: List<Item>) {}
    override fun onFailed(statusCode: Int, errorMessage: String) {}
})

// Modern v4 Coroutine Flow style (recommended)
fetchAsFlow { apiService.getItemsSuspend() }.collect { resource ->
    when (resource) {
        is Resource.Loading -> updateState { copy(isLoading = true) }
        is Resource.Success -> updateState { copy(isLoading = false, items = resource.result.orEmpty()) }
        is Resource.Error -> updateState { copy(isLoading = false, error = resource.message) }
    }
}
```

### 6. Migrate Activity Transitions & Back Navigation

- Replace deprecated `overridePendingTransition(...)` calls with `FrogoSingleAnimation.customAnimationOptions(context, enterAnim, exitAnim)` (returns an `ActivityOptionsCompat` `Bundle?` for `startActivity(intent, options)`) or native Compose transitions in `FrogoSingleAnimationCompose`.
- Replace `onBackPressed()` overrides with `override fun onBackPressedExt()` in `FrogoActivity` / `FrogoComposeActivity`, which delegates to AndroidX `OnBackPressedCallback`.

### 7. Audit ProGuard / R8 Rules

If you copied old v3 wildcard ProGuard rules (`-keep class com.frogobox.**`) into your app's `proguard-rules.pro`, remove them so R8 Full Mode can strip unused SDK classes. See [ProGuard & R8](ProGuard-and-R8) for exact guidance.

> [!WARNING]
> Frogo SDK enforces a **Zero Warning Suppression Policy**. Never silence deprecation compiler warnings—always migrate to the modern API listed above.

---

## Related Pages

- [Getting Started](Getting-Started)
- [Architecture & UDF/MVI](Architecture)
- [ProGuard & R8](ProGuard-and-R8)
- [Changelog](Changelog)
