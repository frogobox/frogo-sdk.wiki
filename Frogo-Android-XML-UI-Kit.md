# Frogo Android: XML UI Kit & Shimmer

100% Kotlin Shimmer skeleton views, pinch-to-zoom `ZoomImageView`, XML view & activity transition animations, `ParticleSystem` fireworks, and 28 canvas-drawn loading indicators.

> **Module:** `:frogo-android` · **Packages:** `com.frogobox.sdk.widget.*`, `com.frogobox.ui.*` · **Docs Mirror:** [View on GitHub Pages](https://frogobox.github.io/frogo-sdk/reference/frogo-android/xml-ui-kit)

---

## 1. 100% Kotlin Shimmer Skeleton (`com.frogobox.sdk.widget.shimmer`)

Converted from legacy Java to clean Kotlin in v4.0.0:

| Class | Key Methods |
| :--- | :--- |
| `FrogoShimmerFrameLayout` | `startShimmer()`, `stopShimmer()`, `isShimmerStarted()`, `showShimmer(startShimmer)`, `hideShimmer()`, `isShimmerVisible()` |
| `FrogoShimmer` | `AlphaHighlightBuilder()` & `ColorHighlightBuilder()` supporting `setDirection`, `setShape`, `setDuration`, `setBaseAlpha`, `setHighlightAlpha`, `setTilt`, `setRepeatCount`, `setRepeatMode`, `setAutoStart`, `setBaseColor`, `setHighlightColor`, `build()` |
| `FrogoShimmerDrawable` | Standalone drawable with `startShimmer()`, `stopShimmer()`, `isShimmerStarted()` |

```xml
<com.frogobox.sdk.widget.shimmer.FrogoShimmerFrameLayout
    android:id="@+id/shimmerContainer"
    android:layout_width="match_parent"
    android:layout_height="wrap_content">

    <include layout="@layout/item_placeholder_card" />
</com.frogobox.sdk.widget.shimmer.FrogoShimmerFrameLayout>
```

```kotlin
binding.shimmerContainer.startShimmer()
// Once data loads:
binding.shimmerContainer.stopShimmer()
binding.shimmerContainer.hideShimmer()
```

---

## 2. Pinch-to-Zoom ImageView (`com.frogobox.sdk.widget.zoomimageview`)

`ZoomImageView` extends `AppCompatImageView` with multi-touch pinch zoom, pan bounds clamping (`fixTrans()`, `getFixTrans(...)`, `getFixDragTrans(...)`), and `setMaxZoom(x: Float)`.

```kotlin
binding.zoomImageView.setMaxZoom(4f)
```

---

## 3. XML View & Activity Animations (`com.frogobox.ui.animation`)

### A. View Animator Engine (`FrogoAnimation` & `com.frogobox.ui.animation.core`)

| Animation Group | Preset Methods (returning `AnimatorSet`) |
| :--- | :--- |
| `Attention` | `Bounce`, `Flash`, `Pulse`, `Ruberband`, `Shake`, `Standup`, `Swing`, `Tada`, `Wave`, `Wobble` |
| `Bounce` | `In`, `InLeft`, `InRight`, `InUp`, `InDown` |
| `Fade` | `In`, `InLeft`, `InRight`, `InUp`, `InDown`, `Out`, `OutLeft`, `OutRight`, `OutUp`, `OutDown` |
| `Flip` | `InX`, `InY`, `OutX`, `OutY` |
| `Rotate` | `In`, `InDownLeft`, `InDownRight`, `InUpLeft`, `InUpRight`, `Out`, `OutDownLeft`, `OutDownRight`, `OutUpLeft`, `OutUpRight` |
| `Slide` | `InDown`, `InLeft`, `InRight`, `InUp`, `OutDown`, `OutLeft`, `OutRight`, `OutUp` |
| `Zoom` | `In`, `InDown`, `InLeft`, `InRight`, `InUp`, `Out`, `OutDown`, `OutLeft`, `OutRight`, `OutUp` |

```kotlin
import com.frogobox.ui.animation.FrogoAnimation
import com.frogobox.ui.animation.core.Attention

FrogoAnimation().apply {
    setAnimation(Attention.Tada(binding.btnAction))
    setDuration(700L)
    start()
}
```

### B. Activity Transitions (`FrogoSingleAnimation`)
Modern `ActivityOptionsCompat` helper `customAnimationOptions(context, enterAnim, exitAnim): Bundle?` plus 15 named presets: `slideLeft`, `slideRight`, `slideDown`, `slideUp`, `zoom`, `fade`, `windmill`, `spin`, `diagonal`, `split`, `shrink`, `card`, `inAndOut`, `swipeLeft`, `swipeRight`.

---

## 4. Particle System & Fireworks (`com.frogobox.ui.fireworks`, `com.frogobox.ui.ext`)

- **Quick View Extensions (`com.frogobox.ui.ext`):**
  - `View.frogoStartAnimation(isRepeat: Boolean)`
  - `View.setOneShotFireWorks(activity, @DrawableRes drawableRes)`
  - `View.setEmitFireWorks(activity, @DrawableRes drawableRes)`
  - `View.setEmitFireWorks(viewGroup, @DrawableRes drawableRes)`
- **Configurable `ParticleSystem`:** Supports `setSpeedRange`, `setSpeedModuleAndAngleRange`, `setSpeedByComponentsRange`, `setInitialRotationRange`, `setScaleRange`, `setRotationSpeed`, `setAcceleration`, `setFadeOut`, `emit`, `emitWithGravity`, `oneShot`, `stopEmitting`, `cancel`, and `setFPS`.
- **Initializers & Modifiers:** `AccelerationInitializer`, `RotationInitializer`, `RotationSpeedInitializer`, `ScaleInitializer`, `SpeedByComponentsInitializer`, `SpeedModuleAndRangeInitializer`, `AccelerationModifier`, `AlphaModifier`, `ScaleModifier`.

---

## 5. 28 XML Loading Indicators (`com.frogobox.ui.loadingindicator`)

`FrogoLoadingIndicatorView` renders 28 customizable canvas indicators (preserved automatically by `frogo-android/consumer-rules.pro` under R8 Full Mode):

<details>
<summary>View all 28 supported indicator class names</summary>

1. `BallBeatIndicator`
2. `BallClipRotateIndicator`
3. `BallClipRotateMultipleIndicator`
4. `BallClipRotatePulseIndicator`
5. `BallGridBeatIndicator`
6. `BallGridPulseIndicator`
7. `BallPulseIndicator`
8. `BallPulseRiseIndicator`
9. `BallPulseSyncIndicator`
10. `BallRotateIndicator`
11. `BallScaleIndicator`
12. `BallScaleMultipleIndicator`
13. `BallScaleRippleIndicator`
14. `BallScaleRippleMultipleIndicator`
15. `BallSpinFadeLoaderIndicator`
16. `BallTrianglePathIndicator`
17. `BallZigZagDeflectIndicator`
18. `BallZigZagIndicator`
19. `CubeTransitionIndicator`
20. `LineScaleIndicator`
21. `LineScalePartyIndicator`
22. `LineScalePulseOutIndicator`
23. `LineScalePulseOutRapidIndicator`
24. `LineSpinFadeLoaderIndicator`
25. `PacmanIndicator`
26. `SemiCircleSpinIndicator`
27. `SquareSpinIndicator`
28. `TriangleSkewSpinIndicator`

</details>

```xml
<com.frogobox.ui.loadingindicator.FrogoLoadingIndicatorView
    android:id="@+id/loadingIndicator"
    android:layout_width="48dp"
    android:layout_height="48dp"
    app:indicatorName="BallPulseIndicator" />
```

---

## Related Pages

- [Frogo Android: Base & UDF](Frogo-Android-Base-and-UDF)
- [Frogo Android: Utilities & Extensions](Frogo-Android-Utilities-and-Extensions)
- [Frogo Compose: Animations & Loaders](Frogo-Compose-Animations-and-Loaders)
- [ProGuard & R8](ProGuard-and-R8)
