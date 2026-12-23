# Frogo Android: Data, Delegates & Piracy

Type-safe Jetpack DataStore & SharedPreferences delegation, repository base classes, and anti-piracy / integrity verification via `PiracyChecker` and `PiracyDelegates`.

> **Module:** `:frogo-android` · **Packages:** `com.frogobox.sdk.delegate.*`, `com.frogobox.sdk.source`, `com.frogobox.sdk.piracychecker.*` · **Docs Mirror:** [View on GitHub Pages](https://frogobox.github.io/frogo-sdk/reference/frogo-android/data-and-delegates)

---

## 1. Jetpack DataStore Delegates (`com.frogobox.sdk.delegate.datastore`)

Modern asynchronous key-value storage built on `androidx.datastore:datastore-preferences:1.3.0`.

| Type | Key Methods |
| :--- | :--- |
| `DataStoreDelegates` | **Reactive Flows:** `getPreferenceFlow(key, defaultValue)`, `getStringFlow(key, defaultValue)`, `getIntFlow(...)`, `getBooleanFlow(...)`, `getFloatFlow(...)`, `getLongFlow(...)`<br>**Suspend Getters:** `getPreference(...)`, `getString(...)`, `getInt(...)`, `getBoolean(...)`, `getFloat(...)`, `getLong(...)`<br>**Suspend Writers:** `savePreference(...)`, `saveString(...)`, `saveInt(...)`, `saveBoolean(...)`, `saveFloat(...)`, `saveLong(...)`, `remove(key)`, `removePreference(key)`, `clearAllPreferences()` |
| `DataStoreDelegatesImpl(dataStore: DataStore<Preferences>)` | Production implementation backed by `DataStore<Preferences>`. |

```kotlin
import android.content.Context
import androidx.datastore.preferences.preferencesDataStore
import com.frogobox.sdk.delegate.datastore.DataStoreDelegates
import com.frogobox.sdk.delegate.datastore.DataStoreDelegatesImpl

private val Context.appDataStore by preferencesDataStore(name = "app_settings")

class SettingsRepository(context: Context) :
    DataStoreDelegates by DataStoreDelegatesImpl(context.appDataStore) {

    val isDarkMode = getBooleanFlow("dark_mode", defaultValue = false)

    suspend fun setDarkMode(enabled: Boolean) {
        saveBoolean("dark_mode", enabled)
    }
}
```

> [!TIP]
> Swap `DataStoreDelegatesImpl` with `FakeDataStoreDelegates` (`com.frogobox.sdk.test`) in unit tests for zero disk I/O. See [Testing Guide](Testing-Guide).

---

## 2. SharedPreferences Delegates (`com.frogobox.sdk.delegate.preference`)

Synchronous Kotlin delegation wrapper around `SharedPreferences`.

| Type | Key Methods |
| :--- | :--- |
| `PreferenceDelegates` | `savePrefString`, `savePrefInt`, `savePrefBoolean`, `savePrefFloat`, `savePrefLong`, `getPrefString`, `getPrefInt`, `getPrefBoolean`, `getPrefFloat`, `getPrefLong` (each with and without `defaultValue`), generic `<T> save(key, value)` & `<T> get(key, defaultValue)`, `deletePref(key)`, `nukePref()` |
| `PreferenceDelegatesImpl(context, prefName)` | Production implementation + `contains(key: String): Boolean` |

#### Lazy Activity Extension (`com.frogobox.sdk.ext`)
```kotlin
import com.frogobox.sdk.ext.preference

class MainActivity : FrogoBindActivity<ActivityMainBinding>() {
    private val prefs by preference("user_session")

    override fun onCreateExt(savedInstanceState: Bundle?) {
        prefs.savePrefString("locale", "en")
        val locale = prefs.getPrefString("locale", "en")
    }
}
```

---

## 3. Repository & Data Source Hierarchy (`com.frogobox.sdk.source`)

Extends `CoreDataSource` (`com.frogobox.coresdk.source`) so repositories and data sources automatically track coroutine `Job` subscriptions and share preference delegation:

| Class | Constructor / Inheritance | Purpose |
| :--- | :--- | :--- |
| `FrogoLocalDataSource` | `open class FrogoLocalDataSource(preferences: PreferenceDelegates) : CoreDataSource(), PreferenceDelegates by preferences` | Local persistence layer (Room + SharedPreferences delegation) |
| `FrogoRemoteDataSource` | `open class FrogoRemoteDataSource : CoreDataSource()` | Remote API layer using `FrogoApiClient` |
| `FrogoRepository` | `open class FrogoRepository(localDataSource: FrogoLocalDataSource) : CoreDataSource(), PreferenceDelegates by localDataSource` | Single source of truth coordinating local and remote data sources |

```kotlin
import com.frogobox.sdk.source.FrogoLocalDataSource
import com.frogobox.sdk.source.FrogoRemoteDataSource
import com.frogobox.sdk.source.FrogoRepository

class ArticleRepository(
    localDataSource: FrogoLocalDataSource,
    private val remoteDataSource: FrogoRemoteDataSource
) : FrogoRepository(localDataSource) {

    fun getCachedToken(): String = getPrefString("auth_token")
}
```

---

## 4. Anti-Piracy & Integrity Checks

### A. `PiracyDelegates` (`com.frogobox.sdk.delegate.piracy`)
High-level Kotlin delegate interface combining `PiracyVerifyDelegates` and `PiracyCheckRootDelegates`:

| Interface / Class | Key Methods |
| :--- | :--- |
| `PiracyDelegates` / `PiracyDelegatesImpl` | `setupPiracyDelegate(context, activity)`, `setupPiracyDelegatesDebug(isDebug)`, `setupSigningCertificates(vararg certificates)`, `setupUnauthorizedAppBlockPrefs(preferencesName, preferenceName)`, `connectPiracyChecker(callback)`, `showPiracedDialog(message, callback)`, `piracyMessage(isEmulator)`, `isEmulator()` |
| `PiracyVerifyDelegates` | `readSignature()`, `showApkSignatures()`, `verifySignature(...)`, `verifyInstallerId(...)`, `verifyUnauthorizedApps(...)`, `verifyStores(...)`, `verifyDebug(...)`, `verifyEmulator(...)` |
| `PiracyCheckRootDelegates` | `checkRootMethod1()`, `checkRootMethod2()`, `checkRootMethod3()` |
| `PiracyCallback` / `PiracyMessage` | `doOnPirated(message: PiracyMessage(title, description))` |

### B. `PiracyChecker` DSL (`com.frogobox.sdk.piracychecker`)
Fluent DSL available as `Context.piracyChecker { ... }` and `Fragment.piracyChecker { ... }`:

| Builder Method | Description |
| :--- | :--- |
| `enableGooglePlayLicensing(licenseKeyBase64)` | Verifies Google Play LVL licensing |
| `enableSigningCertificate(signature)` / `enableSigningCertificates(...)` | Verifies APK signing certificate(s) |
| `enableInstallerId(vararg installerID: InstallerID)` | Verifies allowed app store installer IDs |
| `enableUnauthorizedAppsCheck()` / `blockIfUnauthorizedAppUninstalled(...)` | Detects known piracy/patching tools |
| `enableStoresCheck()` / `enableDebugCheck()` / `enableAPKCheck()` / `enableEmulatorCheck(deepCheck)` / `enableFoldersCheck()` | Additional runtime integrity checks |
| `display(Display.DIALOG \| Display.ACTIVITY)` | Shows `PiracyCheckerDialog` or `LicenseActivity` on failure |
| `callback { allow { ... }; doNotAllow { error, app -> ... }; onError { error -> ... } }` | Handles verification results via `PiracyCheckerCallbacksDSL` |
| `start()` / `destroy()` | Executes and cleans up verification resources |

```kotlin
import com.frogobox.sdk.piracychecker.callback
import com.frogobox.sdk.piracychecker.enums.Display
import com.frogobox.sdk.piracychecker.enums.InstallerID
import com.frogobox.sdk.piracychecker.piracyChecker

val checker = piracyChecker {
    enableInstallerId(InstallerID.GOOGLE_PLAY)
    enableUnauthorizedAppsCheck()
    display(Display.DIALOG)
    callback {
        allow { /* App verified */ }
        doNotAllow { error, pirateApp -> /* Handle unauthorized install */ }
        onError { error -> /* Handle license check error */ }
    }
}
checker.start()
```

---

## Related Pages

- [Frogo Core](Frogo-Core)
- [Frogo Android: Base & UDF](Frogo-Android-Base-and-UDF)
- [Testing Guide](Testing-Guide)
- [ProGuard & R8](ProGuard-and-R8)
