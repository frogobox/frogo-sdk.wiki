# Frogo Compose: Animations, Fireworks & Loaders

Native Jetpack Compose attention/entrance animation modifiers, Compose Navigation transitions, interactive particle Fireworks canvas, and both native Compose Canvas and 28-style loading indicators.

> **Module:** `:frogo-compose` · **Packages:** `com.frogobox.composeui.animation`, `com.frogobox.composeui.fireworks`, `com.frogobox.composeui.ext`, `com.frogobox.composeui.loadingindicator`, `com.frogobox.composeui.widget` · **Docs Mirror:** [View on GitHub Pages](https://frogobox.github.io/frogo-sdk/reference/frogo-compose/animations-and-loaders)

---

## 1. Native Compose Modifier Animations (`com.frogobox.composeui.animation`)

### `Modifier.frogoAnimationCompose`
```kotlin
fun Modifier.frogoAnimationCompose(
    type: FrogoAnimationComposeType,
    trigger: Any? = null,
    durationMillis: Int = 1000,
    repeat: Boolean = false
): Modifier
```

Supported `FrogoAnimationComposeType` values (14):
`Bounce`, `Flash`, `Pulse`, `Rubberband`, `Shake`, `Standup`, `Swing`, `Tada`, `Wave`, `Wobble`, `FadeIn`, `FadeOut`, `ZoomIn`, `ZoomOut`.

Convenience modifier in `com.frogobox.composeui.ext`:
- `Modifier.frogoStartAnimationCompose(isRepeat: Boolean = false, trigger: Any? = null)`

### `FrogoSingleAnimationCompose` (Navigation / `AnimatedContent` Transitions)
Prebuilt `EnterTransition` / `ExitTransition` pairs (500 ms tween) for Compose Navigation `NavHost` and `AnimatedVisibility`:
- `slideLeftEnter` / `slideLeftExit`, `slideRightEnter` / `slideRightExit`
- `slideDownEnter` / `slideDownExit`, `slideUpEnter` / `slideUpExit`
- `zoomEnter` / `zoomExit`, `fadeEnter` / `fadeExit`
- `windmillEnter` / `windmillExit`, `spinEnter` / `spinExit`
- `diagonalEnter` / `diagonalExit`, `splitEnter` / `splitExit`
- `shrinkEnter` / `shrinkExit`, `cardEnter` / `cardExit`
- `inAndOutEnter` / `inAndOutExit`
- `swipeLeftEnter` / `swipeLeftExit`, `swipeRightEnter` / `swipeRightExit`

> [!NOTE]
> `com.frogobox.composeui.animation` also mirrors the View-interop `FrogoAnimation`, `FrogoSingleAnimation`, and `core.*` (`Attention`, `Bounce`, `Fade`, `Flip`, `Rotate`, `Slide`, `Zoom`) helpers for hybrid XML/Compose apps.

---

## 2. Fireworks Particle Canvas (`com.frogobox.composeui.fireworks` & `com.frogobox.composeui.ext`)

| Symbol | Package | Purpose |
| :--- | :--- | :--- |
| `rememberFrogoFireworksStateCompose()` | `com.frogobox.composeui.fireworks` | Remembers a `FrogoFireworksStateCompose` particle simulation controller |
| `FrogoFireworksStateCompose` | `com.frogobox.composeui.fireworks` | `explode(x, y, colors, count = 60)`, `startEmit(x, y, colors, rateMillis = 40L)`, `stopEmit()`, `update(elapsedMillis)` |
| `FrogoFireworksCompose(state, modifier)` | `com.frogobox.composeui.fireworks` | Full-overlay Compose `Canvas` rendering active `FrogoParticleCompose` particles |
| `Modifier.frogoClickWithFireworksCompose(state, colors, ...)` | `com.frogobox.composeui.ext` | Triggers a fireworks burst automatically at the tapped composable's coordinates |

> [!IMPORTANT]
> Import `frogoClickWithFireworksCompose` from **`com.frogobox.composeui.ext`** (not `com.frogobox.composeui.fireworks`).

---

## 3. Compose Loading Indicators

Frogo Compose offers **two** loading indicator APIs depending on whether you want pure Compose Canvas or all 28 classic styles:

### Option A: Pure Compose Canvas (`com.frogobox.composeui.loadingindicator`)
Zero AndroidView interop overhead. `FrogoLoadingIndicatorCompose` dispatches to 5 native Compose Canvas composables:

| `indicatorName` (Full / Short Alias) | Standalone Composable |
| :--- | :--- |
| `"BallPulseIndicator"` / `"BallPulse"` | `BallPulseIndicatorCompose(color, modifier)` |
| `"BallClipRotateIndicator"` / `"BallClipRotate"` | `BallClipRotateIndicatorCompose(color, modifier)` |
| `"BallScaleIndicator"` / `"BallScale"` | `BallScaleIndicatorCompose(color, modifier)` |
| `"LineScaleIndicator"` / `"LineScale"` | `LineScaleIndicatorCompose(color, modifier)` |
| `"PacmanIndicator"` / `"Pacman"` | `PacmanIndicatorCompose(color, modifier)` |

### Option B: All 28 Classic Indicator Styles (`com.frogobox.composeui.widget.FrogoLoadingIndicator`)
Wraps `FrogoLoadingIndicatorView` via `AndroidView` so you can pass any of the 28 classic indicator class names (e.g., `"BallSpinFadeLoaderIndicator"`, `"CubeTransitionIndicator"`, `"TriangleSkewSpinIndicator"`). Consumer R8 rules in `frogo-compose/consumer-rules.pro` keep all 28 indicator classes automatically.

---

## Complete Interactive Example

```kotlin
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.padding
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableIntStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.unit.dp
import com.frogobox.composeui.animation.FrogoAnimationComposeType
import com.frogobox.composeui.animation.frogoAnimationCompose
import com.frogobox.composeui.ext.frogoClickWithFireworksCompose
import com.frogobox.composeui.fireworks.FrogoFireworksCompose
import com.frogobox.composeui.fireworks.rememberFrogoFireworksStateCompose
import com.frogobox.composeui.loadingindicator.FrogoLoadingIndicatorCompose
import com.frogobox.composeui.widget.FrogoButton
import com.frogobox.composeui.widget.FrogoLoadingIndicator
import com.frogobox.composeui.widget.FrogoSpacerMediumHeight

@Composable
fun CelebrationAndLoadersDemo() {
    val fireworksState = rememberFrogoFireworksStateCompose()
    var pulseTrigger by remember { mutableIntStateOf(0) }

    Box(modifier = Modifier.fillMaxSize()) {
        Column(modifier = Modifier.padding(24.dp)) {
            FrogoButton(
                text = "Celebrate",
                onClick = { pulseTrigger++ },
                modifier = Modifier
                    .frogoAnimationCompose(
                        type = FrogoAnimationComposeType.Tada,
                        trigger = pulseTrigger
                    )
                    .frogoClickWithFireworksCompose(state = fireworksState)
            )

            FrogoSpacerMediumHeight()

            // Native Compose Canvas indicator (5 built-in styles)
            FrogoLoadingIndicatorCompose(
                indicatorName = "PacmanIndicator",
                color = Color(0xFF009688),
                size = 48.dp
            )

            FrogoSpacerMediumHeight()

            // Full 28-style indicator via AndroidView wrapper
            FrogoLoadingIndicator(
                indicatorName = "BallSpinFadeLoaderIndicator",
                indicatorColor = Color(0xFF047857),
                size = 48.dp
            )
        }

        FrogoFireworksCompose(
            state = fireworksState,
            modifier = Modifier.fillMaxSize()
        )
    }
}
```

---

## Related Pages

- [Frogo Compose: Architecture & Theme](Frogo-Compose-Architecture)
- [Frogo Compose: Base Widgets](Frogo-Compose-Widgets)
- [Frogo Android: XML UI Kit](Frogo-Android-XML-UI-Kit)
- [ProGuard & R8](ProGuard-and-R8)
