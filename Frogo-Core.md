# Frogo Core (`frogo-core`)

Pure Kotlin/JVM networking client, sealed `Resource` wrappers, Retrofit coroutine `Flow` extensions, and lifecycle-aware data source base class—with zero Android framework dependencies.

> **Module:** `:frogo-core` · **Package:** `com.frogobox.coresdk` · **Artifact:** `com.github.frogobox.frogo-sdk:frogo-core:4.0.2` · **Docs Mirror:** [View on GitHub Pages](https://frogobox.github.io/frogo-sdk/reference/frogo-core)

---

## Dependencies Exposed via `api`

- `com.squareup.okhttp3:okhttp:5.5.1` & `logging-interceptor:5.5.1`
- `com.squareup.retrofit2:retrofit:3.0.0` & `converter-gson:3.0.0`
- `com.google.code.gson:gson:2.15.0`
- `org.jetbrains.kotlinx:kotlinx-coroutines-core:1.11.0`

> [!IMPORTANT]
> The verified v4.0.2 package namespace for `frogo-core` is **`com.frogobox.coresdk`** (not `com.frogobox.coreutil`).

---

## Complete API Reference (`com.frogobox.coresdk`)

### 1. `FrogoApiClient` (`com.frogobox.coresdk.source`)

Thread-safe Retrofit and OkHttp client builder sharing a lazy singleton base `OkHttpClient` pool.

| Method | Signature | Description |
| :--- | :--- | :--- |
| `clientWithInterceptor` | `fun clientWithInterceptor(timeout: Long? = 30L, chuckInterceptor: Interceptor? = null, interceptors: List<Interceptor> = emptyList(), isDebug: Boolean = false): OkHttpClient` | Forks the shared `OkHttpClient` pool with configurable read/write/connect timeouts (seconds), `HttpLoggingInterceptor` (`BODY` in debug, `NONE` in release), optional inspector interceptor, and custom interceptors. |
| `create<T>` | `inline fun <reified T> create(url: String, isDebug: Boolean = false, timeout: Long? = 30L, chuckInterceptor: Interceptor? = null, interceptors: List<Interceptor> = emptyList()): T` | Builds a Gson-backed Retrofit service. Automatically appends a trailing `/` to `url` if missing. |

#### Example: Creating a Retrofit Service

```kotlin
import com.frogobox.coresdk.source.FrogoApiClient
import okhttp3.Interceptor
import retrofit2.Response
import retrofit2.http.GET

interface ArticleApi {
    @GET("articles")
    suspend fun getArticles(): Response<List<ArticleDto>>
}

val authInterceptor = Interceptor { chain ->
    val request = chain.request().newBuilder()
        .addHeader("Authorization", "Bearer <token>")
        .build()
    chain.proceed(request)
}

val articleApi: ArticleApi = FrogoApiClient.create(
    url = "https://api.example.com/v1",
    isDebug = true,
    timeout = 30L,
    interceptors = listOf(authInterceptor)
)
```

---

### 2. Sealed Resource Types (`com.frogobox.coresdk.source`)

| Sealed Type | Subclasses | Use Case |
| :--- | :--- | :--- |
| `Resource<out T>` | `Success<out T>(val result: T)`<br>`Error<out T>(val code: Int? = 500, val message: String? = "")`<br>`Loading<out T>()` | Typed API / repository results returning a payload |
| `ResourceState` | `Success()`<br>`Error(val code: Int? = 500, val message: String? = "")`<br>`Loading()` | Void/command operations (delete, logout, sync) |
| `DownloadResource` | `Success(val localPath: String)`<br>`Loading(val progress: Int? = 0)`<br>`Error(val message: String)` | File downloads with percentage progress and local path result |

---

### 3. Coroutine & Callback Retrofit Extensions (`com.frogobox.coresdk.ext`)

| Function | Signature | Description |
| :--- | :--- | :--- |
| `fetchAsFlow` | `fun <T> fetchAsFlow(call: suspend () -> Response<T>): Flow<Resource<T?>>` | Emits `Resource.Loading()`, invokes the suspending Retrofit call, and emits `Resource.Success(body)` or `Resource.Error(code, message)`. |
| `Call<T>.doApiRequest` | `fun <T : Any> Call<T>.doApiRequest(callback: FrogoDataResponse<T>)` | Enqueues a classic Retrofit `Call<T>` and dispatches progress, success, failure, and finish callbacks. |

#### Example: Consuming `fetchAsFlow`

```kotlin
import com.frogobox.coresdk.ext.fetchAsFlow
import com.frogobox.coresdk.source.Resource

suspend fun loadArticles(api: ArticleApi) {
    fetchAsFlow { api.getArticles() }.collect { resource ->
        when (resource) {
            is Resource.Loading -> println("Loading...")
            is Resource.Success -> println("Loaded ${resource.result?.size ?: 0} items")
            is Resource.Error -> println("Error ${resource.code}: ${resource.message}")
        }
    }
}
```

---

### 4. Response Callbacks (`com.frogobox.coresdk.response`)

| Interface | Methods |
| :--- | :--- |
| `BaseResponseCallback` | `onShowProgress()`, `onHideProgress()`, `onFailed(statusCode: Int, errorMessage: String = "")`, `onFinish()` |
| `FrogoDataResponse<T>` | Extends `BaseResponseCallback` + `onSuccess(data: T)` |
| `FrogoStateResponse` | Extends `BaseResponseCallback` + `onSuccess()` |

---

### 5. `CoreDataSource` (`com.frogobox.coresdk.source`)

Abstract base class for tracking and cancelling coroutine `Job` subscriptions across repositories and data sources.

| Method | Signature | Description |
| :--- | :--- | :--- |
| `addSubscribe` | `fun addSubscribe(job: Job)` | Registers an active coroutine `Job` for lifecycle tracking. |
| `onClearDisposables` | `fun onClearDisposables()` | Cancels and clears all tracked `Job` instances (invoke from `ViewModel.onClearDisposable()`). |

---

## Related Pages

- [Architecture & UDF/MVI](Architecture)
- [Frogo Android: Data & Delegates](Frogo-Android-Data-and-Delegates)
- [Testing Guide](Testing-Guide)
- [Getting Started](Getting-Started)
