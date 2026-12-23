# Architecture & UDF/MVI

Understand Frogo SDK's three-layer modular architecture, symmetrical Unidirectional Data Flow (UDF/MVI) ViewModel design, and lifecycle-safe effect consumption.

> **Modules:** `frogo-core`, `frogo-android`, `frogo-compose`, `build-logic` · **Docs Mirror:** [View on GitHub Pages](https://frogobox.github.io/frogo-sdk/guide/architecture)

---

## Multi-Module Dependency Graph

Frogo SDK cleanly separates pure-Kotlin networking from Android platform code and Jetpack Compose UI components.

```mermaid
flowchart TD
    App["Your Android App (Compose / XML)"] --> Compose["frogo-compose (com.frogobox.compose & com.frogobox.composeui)"]
    App --> Android["frogo-android (com.frogobox.sdk & com.frogobox.ui)"]
    Compose -->|api| Android
    Android -->|api| Core["frogo-core (com.frogobox.coresdk - Pure JVM/Kotlin)"]
    BuildLogic["build-logic (Gradle Convention Plugins)"] -. configures .-> Core
    BuildLogic -. configures .-> Android
    BuildLogic -. configures .-> Compose
    BuildLogic -. configures .-> App
```

### Layer Responsibilities

| Layer | Module | Packages | Core Responsibility |
| :--- | :--- | :--- | :--- |
| **Pure Kotlin Core** | `frogo-core` | `com.frogobox.coresdk.*` | `FrogoApiClient`, `Resource` / `ResourceState` / `DownloadResource`, `CoreDataSource`, callback interfaces, and Coroutine/Retrofit extensions. Zero Android framework dependency. |
| **Android Foundation & XML UI** | `frogo-android` | `com.frogobox.sdk.*`, `com.frogobox.ui.*` | `FrogoApplication`, ViewBinding base classes, `FrogoStateViewModel`, DataStore & SharedPreferences delegates, `FrogoRepository`, `PiracyChecker`, connectivity & notifications, 15+ extension files, Shimmer, animations, particles, and 28 XML loading indicators. |
| **Jetpack Compose Kit** | `frogo-compose` | `com.frogobox.compose.*`, `com.frogobox.composeui.*` | Edge-to-Edge Compose activities/fragments, `FrogoComposeStateViewModel`, `ObserveAsEvents`, `FrogoTheme`, 23 base widgets, 25+ M3 templates, 17 Basic/Coil 3/Glide lists, Compose animations, fireworks canvas, and canvas loaders. |
| **Build Conventions** | `build-logic` | `com.frogobox.sdk.buildlogic` | Shared SDK targets (`ProjectSetting`), AGP 9.5.3 / Kotlin 2.5.0 / JVM 17 defaults, Robolectric SDK pinning, and JitPack Maven publishing. |

---

## Unidirectional Data Flow (UDF / MVI) Architecture

Both `frogo-android` (`FrogoStateViewModel`) and `frogo-compose` (`FrogoComposeStateViewModel`) provide an identical, symmetrical UDF/MVI contract:

- **`uiState: StateFlow<STATE>`** — Persistent, immutable screen state exposed as read-only `StateFlow`, updated atomically via `updateState { copy(...) }`.
- **`uiEffect: Flow<EFFECT>`** — One-shot side effects (navigation, toast, snackbar) backed by `Channel<EFFECT>(Channel.BUFFERED)` and exposed via `receiveAsFlow()`. Emitted via `emitEffect(...)` (suspending) or `tryEmitEffect(...)` (non-suspending).
- **`currentState: STATE`** — Protected read-only snapshot of `_uiState.value` inside the ViewModel.

```mermaid
sequenceDiagram
    participant UI as "UI (Compose Screen / Activity)"
    participant VM as "FrogoComposeStateViewModel / FrogoStateViewModel"
    participant Repo as "Repository / FrogoApiClient"

    UI->>VM: User Intent (e.g., loadUsers())
    VM->>VM: updateState { copy(isLoading = true) }
    VM->>Repo: fetchAsFlow { api.getUsers() }
    Repo-->>VM: Resource.Success(data) / Resource.Error
    VM->>VM: updateState { copy(isLoading = false, users = data) }
    VM-->>UI: uiState (StateFlow) renders updated UI
    VM->>VM: emitEffect(ShowSnackbar("Loaded"))
    VM-->>UI: uiEffect (Channel -> ObserveAsEvents) executes once
```

> [!IMPORTANT]
> `FrogoComposeStateViewModel` lives in **`com.frogobox.compose.view`**, and `FrogoStateViewModel` lives in **`com.frogobox.sdk.view`**. Both extend `androidx.lifecycle.ViewModel` and expose `onStart()` and `onClearDisposable()` lifecycle hooks.

---

## Complete UDF/MVI Example (Compose)

```kotlin
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.lifecycle.compose.collectAsStateWithLifecycle
import androidx.lifecycle.viewModelScope
import com.frogobox.compose.util.ObserveAsEvents
import com.frogobox.compose.view.FrogoComposeStateViewModel
import com.frogobox.coresdk.ext.fetchAsFlow
import com.frogobox.coresdk.source.Resource
import kotlinx.coroutines.launch

data class ProfileState(
    val isLoading: Boolean = false,
    val username: String = "",
    val errorMessage: String? = null
)

sealed interface ProfileEffect {
    data class ShowMessage(val text: String) : ProfileEffect
    data object NavigateBack : ProfileEffect
}

class ProfileViewModel(
    private val fetchProfile: suspend () -> retrofit2.Response<String>
) : FrogoComposeStateViewModel<ProfileState, ProfileEffect>(ProfileState()) {

    fun loadProfile() {
        viewModelScope.launch {
            fetchAsFlow { fetchProfile() }.collect { resource ->
                when (resource) {
                    is Resource.Loading -> updateState { copy(isLoading = true, errorMessage = null) }
                    is Resource.Success -> {
                        updateState { copy(isLoading = false, username = resource.result.orEmpty()) }
                        emitEffect(ProfileEffect.ShowMessage("Profile synced"))
                    }
                    is Resource.Error -> {
                        updateState { copy(isLoading = false, errorMessage = resource.message) }
                        emitEffect(ProfileEffect.ShowMessage(resource.message ?: "Request failed"))
                    }
                }
            }
        }
    }
}

@Composable
fun ProfileRoute(
    viewModel: ProfileViewModel,
    onShowMessage: (String) -> Unit,
    onNavigateBack: () -> Unit
) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()

    ObserveAsEvents(viewModel.uiEffect) { effect ->
        when (effect) {
            is ProfileEffect.ShowMessage -> onShowMessage(effect.text)
            ProfileEffect.NavigateBack -> onNavigateBack()
        }
    }

    // Render stateless UI using uiState
}
```

### Why `ObserveAsEvents` Matters
`ObserveAsEvents` (`com.frogobox.compose.util.ObserveAsEvents`) collects the `Channel`-backed `Flow` inside `repeatOnLifecycle(Lifecycle.State.STARTED)` using `Dispatchers.Main.immediate`. This guarantees:
1. One-off events are never re-fired on configuration changes.
2. Events emitted while backgrounded remain buffered in the `Channel` until the UI returns to `STARTED`.
3. No dropped events during immediate dispatch transitions.

---

## Lifecycle Hook Architecture (Base Activities)

Both `FrogoActivity` (XML) and `FrogoComposeActivity` / `FrogoComponentActivity` (Compose) standardize `onCreate` initialization order:
1. `setupEnableEdgeToEdge()` — Calls `androidx.activity.enableEdgeToEdge()`.
2. `setupDoOnBackPressedExt()` — Registers predictive `OnBackPressedCallback`.
3. `setupDelegates()` — Initializes DataStore, Preferences, or Piracy delegates.
4. `setupViewModel()` — Binds ViewModel observers or startup triggers.
5. `setupContentView()` / `setContent { SetupCompose() }` — Inflates ViewBinding or mounts Compose root.
6. `onCreateExt(savedInstanceState)` — Subclass business entry point.

---

## Related Pages

- [Getting Started](Getting-Started)
- [Frogo Core](Frogo-Core)
- [Frogo Android: Base & UDF](Frogo-Android-Base-and-UDF)
- [Frogo Compose: Architecture & Theme](Frogo-Compose-Architecture)
- [Build-Logic Conventions](Build-Logic-Conventions)
- [Testing Guide](Testing-Guide)
