# Frogo Compose: Architecture & Theme

Edge-to-Edge Jetpack Compose base Activities, Fragments, BottomSheets, UDF `FrogoComposeStateViewModel`, lifecycle-safe `ObserveAsEvents`, and Material Design 3 `FrogoTheme`.

> **Module:** `:frogo-compose` · **Packages:** `com.frogobox.compose.view`, `com.frogobox.compose.util`, `com.frogobox.composeui.theme` · **Compose BOM:** `2026.12.00` · **Docs Mirror:** [View on GitHub Pages](https://frogobox.github.io/frogo-sdk/reference/frogo-compose/architecture-and-navigation)

![Frogo Compose Material Design 3 UI Showcase](https://raw.githubusercontent.com/frogobox/frogo-sdk/master/docs/image/compose_ui_mockup.png)

---

## 1. Base Compose Components (`com.frogobox.compose.view`)

| Class / Interface | Base Type | Required Override | Highlights |
| :--- | :--- | :--- | :--- |
| `FrogoComposeActivity` | `AppCompatActivity` | `@Composable override fun SetupCompose()` | Automatic `enableEdgeToEdge()`, predictive back (`OnBackPressedCallback`), `setupDelegates()`, `setupViewModel()`, `setupPiracyMode()`, `setupMonetized()`, `onCreateExt()`, `startActivityResultExt()`, `setupFullScreen()`, `setupHideSystemUI()`, optional `SetupComposePreview()`. |
| `FrogoComponentActivity` | `ComponentActivity` | `@Composable override fun SetupCompose()` | Lightweight non-AppCompat Compose base Activity with `enableEdgeToEdge()`, predictive back, `setupDelegates()`, `setupViewModel()`, `onCreateExt()`, `startActivityResultExt()`, and full-screen helpers. |
| `FrogoComposeNavActivity` | `FrogoComposeActivity` | `@Composable override fun SetupNavigation(navController: NavHostController)` | Pre-wires `rememberNavController()` (`navigation-compose:2.10.2`) inside `SetupCompose()`. |
| `FrogoComposeFragment` | `Fragment` | `@Composable override fun SetupCompose()` | Hosts Compose inside a Fragment `ComposeView` with `setupViewModel()` and `SetupComposePreview()`. |
| `FrogoComposeBottomSheetFragment` | `BottomSheetDialogFragment` | `@Composable override fun SetupCompose()` | Modal bottom sheet Fragment hosting Jetpack Compose content. |
| `FrogoComposeScreen` | `interface` | `Content()` & `Preview()` | Clean contract for structuring modular Compose screen classes. |

---

## 2. UDF / MVI State ViewModel (`com.frogobox.compose.view`)

> [!IMPORTANT]
> `FrogoComposeViewModel` and `FrogoComposeStateViewModel` live in **`com.frogobox.compose.view`** (not `com.frogobox.compose.viewmodel`).

| Class | Key Members |
| :--- | :--- |
| `FrogoComposeViewModel` | `open fun onStart()`, `open fun onClearDisposable()` (invoked in `onCleared()`) |
| `FrogoComposeStateViewModel<STATE, EFFECT>(initialState: STATE)` | `val uiState: StateFlow<STATE>`, `val uiEffect: Flow<EFFECT>`, `protected val currentState: STATE`, `protected fun updateState(reducer: STATE.() -> STATE)`, `protected fun emitEffect(effect: EFFECT)`, `protected fun tryEmitEffect(effect: EFFECT): Boolean`. Automatically closes its buffered `Channel` in `onCleared()`. |

---

## 3. Lifecycle-Safe Effect Collection (`com.frogobox.compose.util`)

```kotlin
@Composable
fun <T> ObserveAsEvents(
    flow: Flow<T>,
    key1: Any? = true,
    key2: Any? = null,
    onEvent: (T) -> Unit
)
```

Collects one-off UI events inside `lifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED)` on `Dispatchers.Main.immediate`, preventing lost events or background leaks.

### End-to-End Activity + ViewModel + `ObserveAsEvents` Example

```kotlin
import android.os.Bundle
import androidx.activity.viewModels
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.SnackbarHostState
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.remember
import androidx.compose.runtime.rememberCoroutineScope
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import androidx.lifecycle.compose.collectAsStateWithLifecycle
import com.frogobox.compose.util.ObserveAsEvents
import com.frogobox.compose.view.FrogoComposeActivity
import com.frogobox.compose.view.FrogoComposeStateViewModel
import com.frogobox.composeui.template.appbar.FrogoTopAppBar
import com.frogobox.composeui.template.scaffold.FrogoScaffold
import com.frogobox.composeui.template.snackbar.FrogoSnackbarHost
import com.frogobox.composeui.theme.FrogoTheme
import com.frogobox.composeui.widget.FrogoButton
import kotlinx.coroutines.launch

data class HomeUiState(val clicks: Int = 0)
sealed interface HomeUiEffect { data class ShowSnackbar(val message: String) : HomeUiEffect }

class HomeViewModel : FrogoComposeStateViewModel<HomeUiState, HomeUiEffect>(HomeUiState()) {
    fun onActionClick() {
        val next = currentState.clicks + 1
        updateState { copy(clicks = next) }
        emitEffect(HomeUiEffect.ShowSnackbar("Clicked $next times"))
    }
}

class HomeActivity : FrogoComposeActivity() {
    private val viewModel: HomeViewModel by viewModels()

    override fun onCreateExt(savedInstanceState: Bundle?) {
        super.onCreateExt(savedInstanceState)
    }

    @Composable
    override fun SetupCompose() {
        val state by viewModel.uiState.collectAsStateWithLifecycle()
        val snackbarHostState = remember { SnackbarHostState() }
        val scope = rememberCoroutineScope()

        ObserveAsEvents(viewModel.uiEffect) { effect ->
            when (effect) {
                is HomeUiEffect.ShowSnackbar -> scope.launch {
                    snackbarHostState.showSnackbar(effect.message)
                }
            }
        }

        FrogoTheme {
            FrogoScaffold(
                topBar = { FrogoTopAppBar(title = "Home") },
                snackbarHost = { FrogoSnackbarHost(hostState = snackbarHostState) }
            ) { padding ->
                Column(modifier = Modifier.padding(padding).padding(16.dp)) {
                    Text(text = "Clicks: ${state.clicks}")
                    FrogoButton(text = "Increment", onClick = viewModel::onActionClick)
                }
            }
        }
    }
}
```

---

## 4. Material Design 3 Theme (`com.frogobox.composeui.theme`)

| Composable / Token | Description |
| :--- | :--- |
| `FrogoTheme(darkTheme, dynamicColor = true, content)` | Official Material 3 theme supporting Android 12+ (`Build.VERSION_CODES.S`) dynamic colors with fallback to `FrogoDarkColorScheme` and `FrogoLightColorScheme`. |
| `FrogoComposeTheme(...)` | Direct alias for `FrogoTheme`. |
| `FrogoDarkColorScheme` | Dark surfaces (`#121212` background, `#1E1E1E` surface, `FrogoColorAccent = #03DAC5` primary, Material 3 surface container hierarchy). |
| `FrogoLightColorScheme` | Light surfaces (`#FAFAFA` background, `#FFFFFF` surface, `FrogoColorPrimary = #6200EE` primary, `#1C1B1F` on-surface ink). |
| `Color.kt` Global Palette | `FrogoColorPrimary`, `FrogoColorPrimaryDark`, `FrogoColorAccent`, `FrogoColorTeal`, `FrogoColorGreen`, `FrogoColorBlue`, `FrogoColorRed`, `FrogoColorAmber`, `FrogoColorOrange`, etc. |

> [!WARNING]
> Do not use `MyApplicationTheme` (deprecated in favor of `FrogoTheme`).

---

## Related Pages

- [Architecture & UDF/MVI](Architecture)
- [Frogo Compose: Base Widgets](Frogo-Compose-Widgets)
- [Frogo Compose: Material 3 Templates](Frogo-Compose-Templates)
- [Frogo Compose: Lists & Media](Frogo-Compose-Lists-and-Media)
- [Frogo Compose: Animations & Loaders](Frogo-Compose-Animations-and-Loaders)
