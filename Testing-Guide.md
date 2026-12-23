# Testing Guide

Write fast, deterministic unit and Robolectric tests for ViewModels, DataStore/Preference delegates, Retrofit APIs, and Compose screens using Frogo SDK's built-in test utilities.

> **Package:** `com.frogobox.sdk.test` · **Stack:** JUnit `4.13.2` · Coroutines Test `1.11.0` · MockK `1.14.13` · Robolectric `4.18.1` · MockWebServer `5.5.1` · **Docs Mirror:** [View on GitHub Pages](https://frogobox.github.io/frogo-sdk/guide/testing)

---

## Built-in Test Utilities (`com.frogobox.sdk.test`)

`frogo-android` ships three zero-boilerplate test helpers ready for immediate use in unit tests:

| Class | Implements / Extends | Purpose |
| :--- | :--- | :--- |
| `MainDispatcherRule` | `org.junit.rules.TestWatcher` | Replaces `Dispatchers.Main` with a `TestDispatcher` (default `StandardTestDispatcher()`) for deterministic ViewModel & coroutine tests. |
| `FakeDataStoreDelegates` | `DataStoreDelegates` | Pure in-memory `MutableStateFlow<Preferences>` fake. Tests `getStringFlow`, `savePreference`, `remove`, and `clearAllPreferences` with zero disk I/O or Robolectric overhead. |
| `FakePreferenceDelegates` | `PreferenceDelegates` | Pure in-memory `ConcurrentHashMap<String, Any>` fake. Tests typed `savePref*`, `getPref*`, generic `save`/`get`, `deletePref`, and `nukePref` without Android `SharedPreferences`. |

> [!NOTE]
> `frogo-android` declares `junit` and `kotlinx-coroutines-test` as `compileOnly`, so your app's test source set supplies its own `testImplementation` versions without pulling test dependencies into release APKs.

---

## Testing UDF ViewModels (`MainDispatcherRule` + `FakeDataStoreDelegates`)

```kotlin
import com.frogobox.compose.view.FrogoComposeStateViewModel
import com.frogobox.sdk.delegate.datastore.DataStoreDelegates
import com.frogobox.sdk.test.FakeDataStoreDelegates
import com.frogobox.sdk.test.MainDispatcherRule
import kotlinx.coroutines.ExperimentalCoroutinesApi
import kotlinx.coroutines.flow.first
import kotlinx.coroutines.test.advanceUntilIdle
import kotlinx.coroutines.test.runTest
import org.junit.Assert.assertEquals
import org.junit.Rule
import org.junit.Test

data class ThemeUiState(val darkMode: Boolean = false)
sealed interface ThemeEffect { data object Saved : ThemeEffect }

class ThemeViewModel(
    private val dataStore: DataStoreDelegates
) : FrogoComposeStateViewModel<ThemeUiState, ThemeEffect>(ThemeUiState()) {

    fun toggleDarkMode(enabled: Boolean) {
        updateState { copy(darkMode = enabled) }
        tryEmitEffect(ThemeEffect.Saved)
    }
}

@OptIn(ExperimentalCoroutinesApi::class)
class ThemeViewModelTest {

    @get:Rule
    val mainDispatcherRule = MainDispatcherRule()

    @Test
    fun `toggleDarkMode updates state and emits Saved effect`() = runTest {
        val fakeStore = FakeDataStoreDelegates()
        val viewModel = ThemeViewModel(fakeStore)

        viewModel.toggleDarkMode(true)
        advanceUntilIdle()

        assertEquals(true, viewModel.uiState.value.darkMode)
        assertEquals(ThemeEffect.Saved, viewModel.uiEffect.first())
    }
}
```

---

## Testing `FakePreferenceDelegates`

```kotlin
import com.frogobox.sdk.test.FakePreferenceDelegates
import org.junit.Assert.assertEquals
import org.junit.Test

class PreferenceRepositoryTest {

    @Test
    fun `saves and clears preferences in memory`() {
        val prefs = FakePreferenceDelegates()

        prefs.savePrefString("token", "abc-123")
        prefs.savePrefInt("launch_count", 4)
        prefs.save("onboarding_done", true)

        assertEquals("abc-123", prefs.getPrefString("token"))
        assertEquals(4, prefs.getPrefInt("launch_count"))
        assertEquals(true, prefs.get("onboarding_done", false))

        prefs.nukePref()
        assertEquals("", prefs.getPrefString("token"))
    }
}
```

---

## Testing Networking with `MockWebServer` (`frogo-core`)

`frogo-core` is a pure JVM module (`frogo.jvm.library`), so `FrogoApiClient` and `fetchAsFlow` tests run directly on the JVM with Square `MockWebServer` (`5.5.1`):

```kotlin
import com.frogobox.coresdk.ext.fetchAsFlow
import com.frogobox.coresdk.source.FrogoApiClient
import com.frogobox.coresdk.source.Resource
import kotlinx.coroutines.flow.toList
import kotlinx.coroutines.test.runTest
import okhttp3.mockwebserver.MockResponse
import okhttp3.mockwebserver.MockWebServer
import org.junit.After
import org.junit.Assert.assertTrue
import org.junit.Before
import org.junit.Test
import retrofit2.Response
import retrofit2.http.GET

interface PingApi {
    @GET("ping")
    suspend fun ping(): Response<Map<String, String>>
}

class PingApiTest {
    private lateinit var server: MockWebServer

    @Before
    fun setUp() {
        server = MockWebServer()
        server.start()
    }

    @After
    fun tearDown() {
        server.shutdown()
    }

    @Test
    fun `fetchAsFlow emits Loading then Success`() = runTest {
        server.enqueue(MockResponse().setResponseCode(200).setBody("""{"status":"ok"}"""))
        val api = FrogoApiClient.create<PingApi>(url = server.url("/").toString())

        val emissions = fetchAsFlow { api.ping() }.toList()

        assertTrue(emissions.first() is Resource.Loading)
        assertTrue(emissions.last() is Resource.Success)
    }
}
```

---

## Robolectric Configuration (`4.18.1`)

When running Android framework tests (Activities, Views, Context extensions, or `FrogoShimmerFrameLayout`) under Robolectric `4.18.1`:
- Frogo SDK's `AndroidLibraryConventionPlugin` configures:
  - `testOptions.unitTests.isIncludeAndroidResources = true`
  - `testOptions.unitTests.isReturnDefaultValues = true`
  - `systemProperty("robolectric.sdk", "34")` on all `Test` tasks for fast, stable Robolectric execution against Compile SDK `37`.

> [!TIP]
> Pin `robolectric.sdk` (e.g., `@Config(sdk = [34])` or via `systemProperty("robolectric.sdk", "34")`) if your project compiles against preview or very new Android SDKs (`37`) to avoid unsupported Robolectric shadow mismatches.

---

## Verification Commands

```bash
# Run all unit tests across frogo-core, frogo-android, frogo-compose, and app
./gradlew testDebugUnitTest

# Run module-specific unit tests
./gradlew :frogo-core:test
./gradlew :frogo-android:testDebugUnitTest
./gradlew :frogo-compose:testDebugUnitTest

# Run Android Lint verification
./gradlew lintDebug
```

---

## Related Pages

- [Architecture & UDF/MVI](Architecture)
- [Frogo Core](Frogo-Core)
- [Frogo Android: Data & Delegates](Frogo-Android-Data-and-Delegates)
- [Build-Logic Conventions](Build-Logic-Conventions)
