# Frogo Android: Base Classes & UDF

Foundation `Application`, Edge-to-Edge & ViewBinding base Activities, Fragments, BottomSheets, and symmetrical UDF/MVI `FrogoStateViewModel`.

> **Module:** `:frogo-android` · **Package:** `com.frogobox.sdk`, `com.frogobox.sdk.view` · **Artifact:** `com.github.frogobox.frogo-sdk:frogo-android:4.0.2` · **Docs Mirror:** [View on GitHub Pages](https://frogobox.github.io/frogo-sdk/reference/frogo-android/base-and-udf)

---

## `FrogoApplication` (`com.frogobox.sdk`)

Abstract `Application` base class with pre-wired `CustomActivityOnCrash` (CAOC) setup and debug-mode hook.

| Method | Signature | Purpose |
| :--- | :--- | :--- |
| `onCreateExt()` | `open fun onCreateExt() {}` | Subclass initialization hook invoked from `Application.onCreate()`. |
| `isDebugMode()` | `open fun isDebugMode(): Boolean` | Controls debug/release behavior (defaults to debug check). |
| `setupCAOC()` | `open fun setupCAOC()` | Configures CustomActivityOnCrash error screen behavior. |
| `customErrorActivity()` | `open fun customErrorActivity(): Class<out Activity>` | Returns the fallback crash activity (defaults to `FrogoCustomCrashActivity::class.java`). |

```kotlin
import com.frogobox.sdk.FrogoApplication

class MyApp : FrogoApplication() {
    override fun isDebugMode(): Boolean = BuildConfig.DEBUG

    override fun onCreateExt() {
        // Initialize app-wide services
    }
}
```

---

## Base Activities (`com.frogobox.sdk.view`)

### `FrogoActivity`
Extends `AppCompatActivity` and enforces a consistent, modern Android lifecycle with automatic Edge-to-Edge (`enableEdgeToEdge()`) and predictive back handling (`OnBackPressedCallback`).

| Hook / Helper | Signature | Description |
| :--- | :--- | :--- |
| `setupEnableEdgeToEdge()` | `open fun setupEnableEdgeToEdge()` | Calls `androidx.activity.enableEdgeToEdge()` by default. |
| `setupSetOnApplyWindowInsetsListener()` | `open fun setupSetOnApplyWindowInsetsListener()` | Override to apply custom `WindowInsets` padding to root views. |
| `setupDoOnBackPressedExt()` | `open fun setupDoOnBackPressedExt()` | Registers `OnBackPressedCallback(true)` delegating to `doOnBackPressedExt()` / `onBackPressedExt()`. |
| `onBackPressedExt()` / `doOnBackPressedExt()` | `open fun onBackPressedExt()` | Modern replacement for legacy `onBackPressed()`. |
| `setupDebugMode()` | `open fun setupDebugMode(): Boolean` | Returns debug status for logging and piracy checks. |
| `setupPiracyMode()` | `open fun setupPiracyMode()` | Hook to attach `PiracyDelegates` or `PiracyChecker`. |
| `setupDelegates()` | `open fun setupDelegates()` | Hook to initialize preferences/datastore/custom delegates. |
| `setupViewModel()` | `open fun setupViewModel()` | Hook to wire ViewModel collectors and startup triggers. |
| `setupMonetized()` | `open fun setupMonetized()` | Optional hook for app-level monetization setup. |
| `setupContentView()` | `open fun setupContentView()` | Overridden automatically by `FrogoBindActivity`. |
| `onCreateExt(savedInstanceState)` | `open fun onCreateExt(savedInstanceState: Bundle?)` | Primary entry point for subclass logic. |
| `startActivityResultExt(intent)` / `setupActivityResultExt(result)` | `ActivityResultLauncher` wrapper | Launches an `Intent` for result and receives `ActivityResult` cleanly. |
| `setupDetailActivity(...)` | `open fun setupDetailActivity(title: String, @DrawableRes actionBackIcon: Int? = null, @ColorRes backgroundColor: Int? = null)` | Configures support ActionBar title, back arrow, and background color. |
| `setupChildFragment(...)` | `open fun setupChildFragment(frameId: Int, fragment: Fragment, addToBackStack: Boolean = false)` | Replaces a child fragment inside `frameId`. |
| `setupFullScreen()` / `setupHideSystemUI()` | WindowInsetsController helpers | Configures immersive full-screen or hidden system bars. |

### `FrogoBindActivity<VB : ViewBinding>`
Extends `FrogoActivity` and automatically manages `binding: VB` inflation and `setContentView(binding.root)`.

```kotlin
import android.os.Bundle
import com.example.app.databinding.ActivityDetailBinding
import com.frogobox.sdk.view.FrogoBindActivity

class DetailActivity : FrogoBindActivity<ActivityDetailBinding>() {

    override fun setupViewBinding(): ActivityDetailBinding =
        ActivityDetailBinding.inflate(layoutInflater)

    override fun onCreateExt(savedInstanceState: Bundle?) {
        super.onCreateExt(savedInstanceState)
        setupDetailActivity(title = "Article Detail")
        binding.tvTitle.text = "Hello from FrogoBindActivity"
    }
}
```

---

## Base Fragments & BottomSheets (`com.frogobox.sdk.view`)

| Class | Base Class | Key Hooks |
| :--- | :--- | :--- |
| `FrogoFragment` | `Fragment` | `onViewCreatedExt(view, savedInstanceState)`, `setupViewModel()`, `setupDelegates()`, `setupChildFragment(frameId, fragment, addToBackStack)`, `checkArgument(argsKey)` |
| `FrogoBindFragment<VB : ViewBinding>` | `FrogoFragment` | `abstract fun setupViewBinding(inflater: LayoutInflater, container: ViewGroup?): VB`; clears binding safely in `onDestroyView()` |
| `FrogoBottomSheet` | `BottomSheetDialogFragment` | `onViewCreatedExt(view, savedInstanceState)`, `setupViewModel()` |
| `FrogoBindBottomSheet<VB : ViewBinding>` | `FrogoBottomSheet` | `abstract fun setupViewBinding(inflater: LayoutInflater, container: ViewGroup?): VB`; clears binding safely in `onDestroyView()` |

```kotlin
import android.os.Bundle
import android.view.LayoutInflater
import android.view.View
import android.view.ViewGroup
import com.example.app.databinding.FragmentFeedBinding
import com.frogobox.sdk.view.FrogoBindFragment

class FeedFragment : FrogoBindFragment<FragmentFeedBinding>() {

    override fun setupViewBinding(
        inflater: LayoutInflater,
        container: ViewGroup?
    ): FragmentFeedBinding = FragmentFeedBinding.inflate(inflater, container, false)

    override fun onViewCreatedExt(view: View, savedInstanceState: Bundle?) {
        binding.tvHeader.text = "Feed Ready"
    }
}
```

---

## UDF / MVI ViewModels (`com.frogobox.sdk.view`)

### `FrogoViewModel`
Lightweight base `ViewModel` providing `open fun onStart() {}` and `open fun onClearDisposable() {}` (automatically invoked from `onCleared()`).

### `FrogoStateViewModel<STATE, EFFECT>(initialState: STATE)`
Symmetrical to `FrogoComposeStateViewModel`, implementing Unidirectional Data Flow with `StateFlow` and buffered `Channel` effects:

| Member | Type / Signature | Visibility |
| :--- | :--- | :--- |
| `uiState` | `StateFlow<STATE>` | `public` |
| `uiEffect` | `Flow<EFFECT>` | `public` |
| `currentState` | `STATE` | `protected` |
| `updateState` | `protected fun updateState(reducer: STATE.() -> STATE)` | `protected` |
| `emitEffect` | `protected fun emitEffect(effect: EFFECT)` | `protected` |
| `tryEmitEffect` | `protected fun tryEmitEffect(effect: EFFECT): Boolean` | `protected` |

```kotlin
import androidx.lifecycle.Lifecycle
import androidx.lifecycle.lifecycleScope
import androidx.lifecycle.repeatOnLifecycle
import com.frogobox.sdk.view.FrogoStateViewModel
import kotlinx.coroutines.launch

data class CounterState(val count: Int = 0)
sealed interface CounterEffect { data class LimitReached(val max: Int) : CounterEffect }

class CounterViewModel : FrogoStateViewModel<CounterState, CounterEffect>(CounterState()) {
    fun increment() {
        if (currentState.count >= 10) {
            emitEffect(CounterEffect.LimitReached(10))
            return
        }
        updateState { copy(count = count + 1) }
    }
}

// Collecting inside FrogoBindActivity:
lifecycleScope.launch {
    repeatOnLifecycle(Lifecycle.State.STARTED) {
        launch { viewModel.uiState.collect { state -> binding.tvCount.text = "${state.count}" } }
        launch { viewModel.uiEffect.collect { effect -> /* handle one-shot effect */ } }
    }
}
```

---

## Related Pages

- [Architecture & UDF/MVI](Architecture)
- [Frogo Android: Data & Delegates](Frogo-Android-Data-and-Delegates)
- [Frogo Android: Utilities & Extensions](Frogo-Android-Utilities-and-Extensions)
- [Frogo Android: XML UI Kit](Frogo-Android-XML-UI-Kit)
- [Frogo Compose: Architecture & Theme](Frogo-Compose-Architecture)
