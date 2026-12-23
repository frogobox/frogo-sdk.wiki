# ProGuard & R8 Rules

Understand how Frogo SDK `v4.0.2` ships lean, modern consumer ProGuard/R8 rules tailored for AGP `9.5.3` R8 Full Mode.

> **R8 Mode:** Full Mode (AGP `9.5.3` default) · **Consumer Files:** `frogo-android/consumer-rules.pro`, `frogo-compose/consumer-rules.pro` · **Docs Mirror:** [View on GitHub Pages](https://frogobox.github.io/frogo-sdk/guide/proguard-r8)

---

## How Frogo SDK Configures R8

| Module | `isMinifyEnabled` | Consumer Rules Exported | Notes |
| :--- | :--- | :--- | :--- |
| `:app` (Showcase) | `true` (`isShrinkResources = true`) | N/A | Uses `proguard-android-optimize.txt` + `proguard-rules.pro` |
| `:frogo-android` | `false` | `consumer-rules.pro` | Exported automatically via `AndroidLibraryConventionPlugin` |
| `:frogo-compose` | `false` | `consumer-rules.pro` | Exported automatically via `AndroidLibraryConventionPlugin` |
| `:frogo-core` | Pure JVM JAR | None required | Gson `2.15.0` & Retrofit `3.0.0` supply their own consumer rules |

> [!TIP]
> You do **not** need to copy any Frogo SDK ProGuard rules into your app's `proguard-rules.pro`. Gradle merges `consumer-rules.pro` from `frogo-android` and `frogo-compose` automatically during release builds.

---

## Exact Consumer Rules Shipped in v4.0.2

### `frogo-android/consumer-rules.pro`
```proguard
# Preserve indicator classes instantiated via reflection in FrogoLoadingIndicatorView
-keep public class com.frogobox.ui.loadingindicator.indicators.** extends com.frogobox.ui.loadingindicator.Indicator {
    public <init>();
}

# Preserve AIDL licensing service interfaces
-keep interface com.android.vending.licensing.** { *; }
```

### `frogo-compose/consumer-rules.pro`
```proguard
# Preserve indicator classes instantiated via reflection in FrogoLoadingIndicatorView
-keep public class com.frogobox.composeui.loadingindicator.indicators.** extends com.frogobox.composeui.loadingindicator.Indicator {
    public <init>();
}
```

### Why Only These Narrow Rules Are Needed
- **`FrogoLoadingIndicatorView`** instantiates the 28 indicator styles by name via `Class.forName(...)` + default constructor. Keeping only `**.indicators.** extends **.Indicator { public <init>(); }` preserves dynamic instantiation while letting R8 shrink everything else.
- **`com.android.vending.licensing.**`** preserves AIDL binder interfaces used by `PiracyChecker` Google Play Licensing checks.

---

## Redundant Rules Removed in v4.x (Do Not Re-Add)

During the Frogo SDK R8 audit, the following legacy wildcard rules were intentionally **removed** because AGP 9 R8 Full Mode and modern libraries handle them natively:

| Removed Rule Category | Why It Is Unnecessary in v4.0.2 |
| :--- | :--- |
| `-keep public class com.frogobox.**` / `-dontwarn com.frogobox.**` | Blanket wildcards block R8 dead-code elimination, class merging, and inlining. R8 automatically traces every SDK symbol referenced by your app. |
| `-keep class com.frogobox.**.model.**` / `dto` / `response` / `request` | App DTOs use `@SerializedName` and/or `@Keep`; package-wide wildcards bloat release DEX size. |
| Gson `@SerializedName` / `@Expose` keep rules | Gson `2.15.0` (>= `2.11.0`) bundles its own consumer R8 rules. |
| `@androidx.annotation.Keep` rules | R8 natively honors `@androidx.annotation.Keep` out of the box. |
| `Parcelable` `CREATOR` rules | `kotlin-parcelize` + `proguard-android-optimize.txt` retain creators automatically. |
| `enum` `values()` / `valueOf(String)` rules | Handled natively by `proguard-android-optimize.txt`. |
| Custom `View` XML inflation constructor rules | AAPT2 generates exact `-keep` rules for every custom view referenced in XML layouts. |
| `-keepattributes *Annotation*,Signature,InnerClasses,EnclosingMethod` | Retained by default in `proguard-android-optimize.txt` and R8. |

---

## Guidance for Your Application's DTOs & Retrofit Models

When defining Gson / Retrofit models in your consuming app under R8 Full Mode:
1. Annotate every JSON-mapped property with `@SerializedName("json_key")`, **or** annotate the data class with `@androidx.annotation.Keep`.
2. Avoid relying on unannotated Kotlin property names for JSON deserialization under R8 obfuscation.
3. Verify release builds with instrumentation or smoke tests exercising Retrofit endpoints, `FrogoLoadingIndicator`, and `PiracyChecker`.

```kotlin
import androidx.annotation.Keep
import com.google.gson.annotations.SerializedName

@Keep
data class UserDto(
    @SerializedName("id") val id: String,
    @SerializedName("display_name") val displayName: String
)
```

---

## Related Pages

- [Migration Guide (v3 → v4)](Migration-Guide-v4)
- [Testing Guide](Testing-Guide)
- [Build-Logic Conventions](Build-Logic-Conventions)
- [Frogo Android: XML UI Kit](Frogo-Android-XML-UI-Kit)
