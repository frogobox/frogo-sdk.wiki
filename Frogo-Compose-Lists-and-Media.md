# Frogo Compose: Lists & Media (Coil 3 / Glide)

17 Jetpack Compose lazy list, grid, staggered grid, list-item, and remote image components across Basic, Coil 3 (`3.7.0`), and Glide Compose (`1.0.0-beta11`).

> **Module:** `:frogo-compose` · **Packages:** `com.frogobox.composeui.list.basic`, `com.frogobox.composeui.list.coil`, `com.frogobox.composeui.list.glide` · **Docs Mirror:** [View on GitHub Pages](https://frogobox.github.io/frogo-sdk/reference/frogo-compose/lists-and-media)

---

## 1. Basic Lists, Grids & Preset Item Layouts (`com.frogobox.composeui.list.basic`)

| File / Composable | Key Parameters |
| :--- | :--- |
| `FrogoLazyColumn<T>` | `data: List<T>`, `modifier`, `contentPadding`, `verticalArrangement`, `key: ((T) -> Any)?`, `emptyContent`, `itemContent: @Composable (index: Int, item: T) -> Unit` |
| `FrogoLazyRow<T>` | `data: List<T>`, `modifier`, `contentPadding`, horizontal arrangement, `key`, `emptyContent`, `itemContent` |
| `FrogoLazyVerticalGrid<T>` | `data: List<T>`, `spanCount: Int`, `modifier`, `contentPadding`, `key`, `emptyContent`, `itemContent` |
| `FrogoLazyVerticalStaggeredGrid<T>` | `data: List<T>`, `spanCount: Int`, `modifier`, `contentPadding`, `key`, `emptyContent`, `itemContent` |
| `FrogoListItem` | `headlineText: String`, `modifier`, `supportingText: String? = null`, `overlineText: String? = null`, `leadingContent`, `trailingContent` |
| `FrogoRvListItems` (`FrogoRvListType1` .. `FrogoRvListType12`) | 12 pre-styled list row layouts (text-only, title + subtitle + description, image + text combinations) accepting `Painter` and optional `onClick` |
| `FrogoRvGridItems` (`FrogoRvGridType1` .. `FrogoRvGridType7`) | 7 pre-styled grid card layouts accepting `Painter` and optional `onClick` |

---

## 2. Coil 3 Lists & Image Components (`com.frogobox.composeui.list.coil`)

Powered by Coil `3.7.0` (`io.coil-kt.coil3:coil-compose:3.7.0` + `coil-network-okhttp:3.7.0`, exposed via `api` by `frogo-compose`).

| Composable | Key Parameters |
| :--- | :--- |
| `FrogoCoilImage` | `imageUrl: String`, `contentDescription: String?`, `modifier`, `placeholder: Painter? = null`, `error: Painter? = null`, `contentScale = ContentScale.Crop`, `crossfadeEnabled = true`, `crossfadeDuration = 300`, `shape = RectangleShape`, `onLoading`, `onSuccess`, `onError` |
| `FrogoCoilListItem` | `imageUrl: String`, `headlineText: String`, `modifier`, `supportingText`, `overlineText`, `trailingContent` |
| `FrogoCoilLazyColumn<T>` | `data: List<T>`, `modifier`, `contentPadding`, `verticalArrangement`, `key`, `emptyContent`, `itemContent: @Composable (index: Int, item: T) -> Unit` |
| `FrogoCoilLazyRow<T>` | `data: List<T>`, `modifier`, `contentPadding`, `key`, `emptyContent`, `itemContent` |
| `FrogoCoilLazyVerticalGrid<T>` | `data: List<T>`, `spanCount: Int`, `modifier`, `contentPadding`, `key`, `emptyContent`, `itemContent` |

> [!TIP]
> Always import Coil 3 directly from **`coil3.compose.AsyncImage`** and **`coil3.request.ImageRequest`** when building custom image composables alongside `FrogoCoilImage`. Never use the legacy Coil 2 `coil.compose.*` package.

### Example: `FrogoCoilLazyColumn` with `FrogoCoilListItem`

```kotlin
import androidx.compose.foundation.layout.PaddingValues
import androidx.compose.runtime.Composable
import androidx.compose.ui.unit.dp
import com.frogobox.composeui.list.coil.FrogoCoilLazyColumn
import com.frogobox.composeui.list.coil.FrogoCoilListItem
import com.frogobox.composeui.template.empty.FrogoEmptyState

data class ArticleUi(val id: String, val title: String, val summary: String, val coverUrl: String)

@Composable
fun ArticleFeed(articles: List<ArticleUi>) {
    FrogoCoilLazyColumn(
        data = articles,
        contentPadding = PaddingValues(16.dp),
        key = { it.id },
        emptyContent = { FrogoEmptyState(title = "No articles yet") }
    ) { _, article ->
        FrogoCoilListItem(
            imageUrl = article.coverUrl,
            headlineText = article.title,
            supportingText = article.summary
        )
    }
}
```

---

## 3. Glide Compose Lists & Image Components (`com.frogobox.composeui.list.glide`)

Powered by Glide `5.0.10` and Glide Compose `1.0.0-beta11` (`com.github.bumptech.glide:compose:1.0.0-beta11`).

| Composable | Key Parameters |
| :--- | :--- |
| `FrogoGlideImage` | `imageUrl: String`, `contentDescription: String?`, `modifier`, `placeholder: Painter? = null`, `error: Painter? = null`, `contentScale = ContentScale.Crop`, `shape = RectangleShape`, `requestBuilderTransform: RequestBuilderTransform<Drawable> = { it }` |
| `FrogoGlideListItem` | `imageUrl: String`, `headlineText: String`, `modifier`, `supportingText`, `overlineText`, `trailingContent` |
| `FrogoGlideLazyColumn<T>` | `data: List<T>`, `modifier`, `contentPadding`, `key`, `emptyContent`, `itemContent` |
| `FrogoGlideLazyRow<T>` | `data: List<T>`, `modifier`, `contentPadding`, `key`, `emptyContent`, `itemContent` |
| `FrogoGlideLazyVerticalGrid<T>` | `data: List<T>`, `spanCount: Int`, `modifier`, `contentPadding`, `key`, `emptyContent`, `itemContent` |

### Example: Rounded `FrogoGlideImage`

```kotlin
import androidx.compose.foundation.layout.size
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import com.frogobox.composeui.list.glide.FrogoGlideImage

@Composable
fun ThumbnailCard(url: String) {
    FrogoGlideImage(
        imageUrl = url,
        contentDescription = "Thumbnail",
        modifier = Modifier.size(96.dp),
        shape = RoundedCornerShape(12.dp)
    )
}
```

---

## Related Pages

- [Frogo Compose: Base Widgets](Frogo-Compose-Widgets)
- [Frogo Compose: Material 3 Templates](Frogo-Compose-Templates)
- [Frogo Compose: Architecture & Theme](Frogo-Compose-Architecture)
- [Migration Guide (v3 → v4)](Migration-Guide-v4)
