# Frogo Android: Utilities & Extensions

Reactive network connectivity observer, fluent notifications, structured logging, built-in utility Activities, validators, audio helpers, and 15+ Kotlin extension files.

> **Module:** `:frogo-android` · **Packages:** `com.frogobox.sdk.network`, `com.frogobox.sdk.notification`, `com.frogobox.sdk.log`, `com.frogobox.sdk.ui`, `com.frogobox.sdk.util`, `com.frogobox.sdk.ext` · **Docs Mirror:** [View on GitHub Pages](https://frogobox.github.io/frogo-sdk/reference/frogo-android/utilities-and-extensions)

---

## 1. Network Connectivity Observer (`com.frogobox.sdk.network`)

Reactive `Flow`-based wrapper around Android `ConnectivityManager.NetworkCallback`:

| Symbol | Description |
| :--- | :--- |
| `FrogoConnectivityObserver` | Interface exposing `fun observe(): Flow<FrogoConnectivityStatus>` |
| `FrogoNetworkConnectivityObserver(context: Context)` | Production implementation emitting live connectivity transitions |
| `FrogoConnectivityStatus` | Enum representing connectivity state (`Available`, `Unavailable`, `Losing`, `Lost`) |

```kotlin
import com.frogobox.sdk.network.FrogoNetworkConnectivityObserver

val connectivityObserver = FrogoNetworkConnectivityObserver(applicationContext)

lifecycleScope.launch {
    connectivityObserver.observe().collect { status ->
        // React to Available / Unavailable / Losing / Lost
    }
}
```

---

## 2. Fluent Notifications (`com.frogobox.sdk.notification`)

`FrogoNotification.Inject(context)` implements `IFrogoNotification` to create Android Notification Channels and dispatch `NotificationCompat` notifications fluently:

- **Channel & Content:** `setChannelId`, `setChannelName`, `setContentIntent`, `setSmallIcon`, `setLargeIcon`, `setContentTitle`, `setContentText`, `setSubText`
- **Behavior & Styling:** `setupAutoCancel()`, `setStyle(...)`, `setupShowWhen()`, `setGroup(groupKey)`, `setGroupSummary()`, `setupWithVibration()`, `setPriorityHigh()`, `setCallCategory()`, `setupWithFrogoStyle()`
- **Advanced Listeners:** `setupActionRemoteInput(FrogoNotifActionRemoteInputListener)`, `setupInboxStyle(FrogoNotifInboxStyleListener)`, `setCustomContentView(FrogoNotifCustomContentViewListener)`, `setCustomBigContentView(...)`
- **Dispatch:** `.build().launch(notificationId)`

```kotlin
import com.frogobox.sdk.notification.FrogoNotification

FrogoNotification.Inject(context)
    .setChannelId("updates_channel")
    .setChannelName("App Updates")
    .setSmallIcon(R.drawable.ic_notification)
    .setContentTitle("Sync Complete")
    .setContentText("All items are up to date.")
    .setupAutoCancel()
    .build()
    .launch(notificationId = 1001)
```

---

## 3. Structured Logging (`com.frogobox.sdk.log`)

Both `FLog` and `FrogoLog` implement `ILog` with concise debug, verbose, info, warning, and error overloads:
- `FLog.d(msg)` / `FLog.d(msg, context)` / `FLog.v(...)` / `FLog.i(...)` / `FLog.w(msg | Throwable | Exception)` / `FLog.e(msg)`
- Constants live in `LogConstant`.

---

## 4. Built-in Activities (`com.frogobox.sdk.ui`)

| Activity | Base Class | Purpose |
| :--- | :--- | :--- |
| `FrogoWebViewActivity` | `FrogoBindActivity<ActivityFrogoWebViewBinding>` | Ready-to-use WebView browser with `FrogoWebViewActivity.startActivityExt(context, url, title)` |
| `FrogoImageViewActivity` | `FrogoBindActivity<ActivityFrogoImageViewBinding>` | Full-screen zoomable image viewer backed by `ZoomImageView` (launched via `Activity.openDetailImageUri(uri)`) |
| `FrogoAboutUsActivity` | `FrogoBindActivity<ActivityFrogoAboutUsBinding>` | Standardized "About Us" screen |
| `FrogoCustomCrashActivity` | `FrogoBindActivity<ActivityFrogoCustomCrashBinding>` | Default crash fallback UI used by `FrogoApplication.customErrorActivity()` |

---

## 5. Utility Classes (`com.frogobox.sdk.util`)

| Class / Object | Key Functions |
| :--- | :--- |
| `FrogoValidator` | `isValidText(text, minLength = 3)`, `isValidEmail(username)`, `isValidPassword(password)`, `isValidPasswordConfirm(password, password_conf)`, `containsSymbolOrDigit(str)` |
| `FrogoFunc` (`IFrogoFunc`) | `createFolderPictureVideo()`, `getVideoFilePath()`, `createAppSpecificFolderPictureVideo(context)`, `getAppSpecificVideoFilePath(context)`, `generateVideoFileName()`, `randomNumber(start, end)`, `isNetworkConnected(context)`, `waitingMoment(delay, listener)` |
| `FrogoMusic(context, musicFile)` (`IFrogoMusic`) | `getMusicPlayer()`, `playMusic()`, `playMusic(isLooping)`, `pauseMusic()`, `stopMusic()`, `release()` |
| `FrogoPagerHelper2(fragmentManager, lifecycle)` (`IFrogoPagerHelper`) | `ViewPager2` `FragmentStateAdapter` helper: `addFragment(fragment)`, `addFragment(fragment, title)`, `getFragments()`, `getTitles()` |
| `SimpleDialogUtil` | `create(context, title, message, listener: OnDialogClickListener)` and lambda overload `create(context, title, message, onPositive = {}, onNegative = {})` |
| `AppExecutors` / `DiskIOThreadExecutor` | Managed `diskIO`, network, and main-thread executors with clean `shutdown()` |

---

## 6. Kotlin Extension Catalog (`com.frogobox.sdk.ext`)

| Extension File | Key Functions |
| :--- | :--- |
| `FrogoActivityExt.kt` | `AppCompatActivity.getViewPager2Adapter()`, `AppCompatActivity.preference(prefName)` |
| `FrogoAny.kt` | `Any?.showLogD/E/I/V/W/WTF(...)`, `FrogoGson`, `Any?.toJson()` |
| `FrogoContextActivityExt.kt` | `Activity.hasExtraExt(extraKey)`, `Activity.openDetailImageUri(uri)`, `Context.startActivityExtShareApp(subject, text)`, `Context.startActivityExtOpenApp(url)` |
| `FrogoContextExt.kt` | `getAppVersionCode()`, `showToast(message, duration)`, `hasCameraPermission()`, `hasReadExtStoragePermission()`, `hasWriteExtStoragePermission()`, `hasNotificationPermission()`, `isNetworkConnected()`, `singleGetSharedPreferences(name)`, `getInstallerId()`, `createMediaPlayer(resId)`, `openPlayStore(packageName)`, `shareApp(packageName, text)`, `getDrawableExt(...)`, `getColorExt(...)`, `getResStringExt(...)`, `getDrawableStringExt(...)`, `getRawStringExt(...)` |
| `FrogoContextFragmentExt.kt` | `<Model> Fragment.newInstanceExt(argsKey, data)` |
| `FrogoFragmentExt.kt` | `Fragment.getViewPager2Adapter()` |
| `FrogoImageViewExt.kt` | `ImageView.setImageExt(uri, placeHolder)`, `ImageView.setImageCompressExt(uri, placeHolder, diskCacheStrategy)` (powered by Glide `5.0.10`) |
| `FrogoJsonExt.kt` | `Context.fetchRawData(sourceRaw, shuffle)`, `Context.getStringJsonFromAsset(filename)` |
| `FrogoRetrofitExt.kt` | `Call<T>.doApiRequest(callback: FrogoDataResponse<T>)` |
| `FrogoStringExt.kt` | `isEmail()`, `isValidPassword(): Pair<Boolean, String?>`, `isLessThan(count)`, `toDate(...)`, `toDateOrNull(...)`, `getUserMention(mention)`, `removeLastChar()` |
| `FrogoTextViewExt.kt` | `TextView.toText()`, `TextView.copyToClipboard()` |
| `FrogoViewExt.kt` | `View.visible()`, `View.gone()`, `View.invisible()`, `progressViewHandle(Boolean)`, `emptyViewHandle(Boolean)`, `errorViewHandle(Boolean)`, `networkViewHandle()` |
| `FrogoViewPager2Ext.kt` | `ViewPager2.getTitles()`, `TabLayout.setupWithViewPager2(viewPager2)`, `TabLayout.setupCustomViewPager2(viewPager, listener: ViewPagerListener<VB>)`, `ViewPager2.getTabView(position, listener)` |
| `FrogoWebViewExt.kt` | `WebView.loadUrlFrogoExt(url, auth, callback: WebViewCallback?, allowCleartext = false)`, `prewarmWebView(context)`, `Context.prewarmWebViewExt()` |

---

## Related Pages

- [Frogo Android: Base & UDF](Frogo-Android-Base-and-UDF)
- [Frogo Android: Data & Delegates](Frogo-Android-Data-and-Delegates)
- [Frogo Android: XML UI Kit](Frogo-Android-XML-UI-Kit)
- [Frogo Core](Frogo-Core)
