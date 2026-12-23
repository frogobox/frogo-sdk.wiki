# Frogo Compose: Material 3 Templates (25+)

Ready-to-assemble Material Design 3 screen templates covering AppBars, BottomSheets, Dialogs, Empty States, Navigation chrome, Pull-to-Refresh, Adaptive Scaffolds, Shimmer skeletons, Snackbars, and Tabs.

> **Module:** `:frogo-compose` · **Package:** `com.frogobox.composeui.template.*` · **Compose BOM:** `2026.12.00` · **Docs Mirror:** [View on GitHub Pages](https://frogobox.github.io/frogo-sdk/reference/frogo-compose/templates)

---

## Template Catalog by Sub-Package

### 1. AppBars (`com.frogobox.composeui.template.appbar`)
| Composable | Key Parameters |
| :--- | :--- |
| `FrogoTopAppBar` | `title: String`, `modifier`, `navigationIcon`, `actions` |
| `FrogoCenterTopAppBar` | `title: String`, `modifier`, `navigationIcon`, `actions` |
| `FrogoMediumTopAppBar` | `title: String`, `modifier`, `navigationIcon`, `actions` |
| `FrogoLargeTopAppBar` | `title: String`, `modifier`, `navigationIcon`, `actions` |
| `FrogoSearchTopAppBar` | `query: String`, `onQueryChange: (String) -> Unit`, ... |
| `FrogoBottomAppBar` | `modifier`, `actions: @Composable RowScope.() -> Unit`, ... |

### 2. BottomSheets (`com.frogobox.composeui.template.bottomsheet`)
| Composable / Model | Key Parameters |
| :--- | :--- |
| `FrogoBottomSheet` | `onDismissRequest: () -> Unit`, ... — Modal Material 3 sheet container |
| `FrogoListBottomSheet<T>` | `onDismissRequest: () -> Unit`, ... — Selectable list modal sheet |
| `FrogoMenuBottomSheet` & `FrogoMenuItem` | `FrogoMenuItem(title: String, icon: ImageVector? = null, onClick: () -> Unit)` |

### 3. Dialogs (`com.frogobox.composeui.template.dialog`)
| Composable | Key Parameters |
| :--- | :--- |
| `FrogoAlertDialog` | `onDismissRequest: () -> Unit`, ... |
| `FrogoConfirmDialog` | `onDismissRequest: () -> Unit`, ... |
| `FrogoInputDialog` | `onDismissRequest: () -> Unit`, ... |
| `FrogoImageDialog` | `onDismissRequest: () -> Unit`, ... |
| `FrogoLoadingDialog` | `modifier`, `backgroundColor = MaterialTheme.colorScheme.surface`, `progressColor = MaterialTheme.colorScheme.primary` |

### 4. Empty States (`com.frogobox.composeui.template.empty`)
| Composable | Key Parameters |
| :--- | :--- |
| `FrogoEmptyState` | `title: String`, `modifier`, `subtitle: String? = null`, `icon: ImageVector? = null`, `actionButtonText: String? = null`, `onActionClick: (() -> Unit)? = null` |
| `FrogoEmptyView` | `modifier`, `title = "NO DATA FOUND"`, `subtitle = "Please insert data here !!!"`, `iconResId = R.drawable.frogo_ic_empty_view`, `titleColor` |

### 5. Navigation Chrome (`com.frogobox.composeui.template.navigation`)
| Composable | Purpose |
| :--- | :--- |
| `FrogoNavigationBar` & `RowScope.FrogoNavigationBarItem` | Compact/phone bottom navigation bar |
| `FrogoNavigationRail` & `FrogoNavigationRailItem` | Medium/foldable & small tablet side rail |
| `FrogoNavigationDrawer` & `FrogoNavigationDrawerItem` | Expanded/tablet permanent or modal navigation drawer |

### 6. Scaffolds & Adaptive Layout (`com.frogobox.composeui.template.scaffold`)
| Symbol | Breakpoints / Purpose |
| :--- | :--- |
| `FrogoScaffold` | Standard Material 3 scaffold wrapper (`topBar`, `bottomBar`, `snackbarHost`, `content`) |
| `FrogoScaffoldWithFab` | Scaffold pre-configured for Floating Action Button slots |
| `FrogoAdaptiveScaffold` & `FrogoWindowWidthSizeClass` | Automatically infers `Compact` (`< 600.dp`, BottomBar), `Medium` (`600.dp..839.dp`, NavigationRail), and `Expanded` (`>= 840.dp`, permanent NavigationDrawer) via `BoxWithConstraints`, avoiding double-consumed start window insets. |

### 7. Pull-to-Refresh, Shimmer, Snackbar & Tabs
| Sub-Package | Symbols |
| :--- | :--- |
| `template.refresh` | `FrogoPullToRefresh(isRefreshing: Boolean, onRefresh: () -> Unit, ...)` |
| `template.shimmer` | `Modifier.frogoShimmerEffect(showShimmer = true, targetValue = 1000f, colors = null)`, `FrogoShimmerItem(modifier, shape = RoundedCornerShape(8.dp))`, `FrogoShimmerTextLine(width: Dp, modifier, height = 16.dp, shape = RoundedCornerShape(4.dp))` |
| `template.snackbar` | `FrogoSnackbarHost(hostState, modifier, snackbar)`, `FrogoSnackbar(snackbarData, modifier)` |
| `template.tab` | `FrogoTabRow(selectedTabIndex, tabs, onTabSelected, ...)`, `FrogoScrollableTabRow(selectedTabIndex, tabs, onTabSelected, ...)` |

---

## Example: Adaptive Screen with Shimmer & Pull-to-Refresh

```kotlin
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.padding
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.Home
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import com.frogobox.composeui.template.appbar.FrogoTopAppBar
import com.frogobox.composeui.template.navigation.FrogoNavigationBar
import com.frogobox.composeui.template.navigation.FrogoNavigationBarItem
import com.frogobox.composeui.template.navigation.FrogoNavigationDrawer
import com.frogobox.composeui.template.navigation.FrogoNavigationDrawerItem
import com.frogobox.composeui.template.navigation.FrogoNavigationRail
import com.frogobox.composeui.template.navigation.FrogoNavigationRailItem
import com.frogobox.composeui.template.refresh.FrogoPullToRefresh
import com.frogobox.composeui.template.scaffold.FrogoAdaptiveScaffold
import com.frogobox.composeui.template.shimmer.FrogoShimmerItem
import com.frogobox.composeui.template.shimmer.FrogoShimmerTextLine

@Composable
fun AdaptiveCatalogScreen(
    isLoading: Boolean,
    isRefreshing: Boolean,
    onRefresh: () -> Unit
) {
    FrogoAdaptiveScaffold(
        topBar = { FrogoTopAppBar(title = "Catalog") },
        bottomBar = {
            FrogoNavigationBar {
                FrogoNavigationBarItem(
                    selected = true,
                    onClick = {},
                    icon = Icons.Default.Home,
                    label = "Home"
                )
            }
        },
        navigationRail = {
            FrogoNavigationRail {
                FrogoNavigationRailItem(
                    selected = true,
                    onClick = {},
                    icon = Icons.Default.Home,
                    label = "Home"
                )
            }
        },
        navigationDrawer = {
            FrogoNavigationDrawer(
                drawerContent = {
                    FrogoNavigationDrawerItem(label = "Home", selected = true, onClick = {})
                }
            )
        }
    ) { innerPadding, _ ->
        FrogoPullToRefresh(
            isRefreshing = isRefreshing,
            onRefresh = onRefresh,
            modifier = Modifier.fillMaxSize().padding(innerPadding)
        ) {
            if (isLoading) {
                Column(modifier = Modifier.padding(16.dp)) {
                    FrogoShimmerItem(modifier = Modifier.fillMaxWidth().height(120.dp))
                    FrogoShimmerTextLine(width = 180.dp, modifier = Modifier.padding(top = 12.dp))
                }
            }
        }
    }
}
```

---

## Related Pages

- [Frogo Compose: Architecture & Theme](Frogo-Compose-Architecture)
- [Frogo Compose: Base Widgets](Frogo-Compose-Widgets)
- [Frogo Compose: Lists & Media](Frogo-Compose-Lists-and-Media)
- [Frogo Compose: Animations & Loaders](Frogo-Compose-Animations-and-Loaders)
