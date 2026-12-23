# Frogo Compose: Base Widgets (23)

Catalog of all 23 Material Design 3 base Compose widgets in the flat `com.frogobox.composeui.widget` package.

> **Module:** `:frogo-compose` · **Package:** `com.frogobox.composeui.widget` · **Compose BOM:** `2026.12.00` · **Docs Mirror:** [View on GitHub Pages](https://frogobox.github.io/frogo-sdk/reference/frogo-compose/widgets)

> [!NOTE]
> All 23 base widget files reside directly under the flat package **`com.frogobox.composeui.widget.*`** (no nested sub-packages).

---

## Complete Widget Catalog (23 Files)

### Actions & Buttons
| Widget | Signature Highlights |
| :--- | :--- |
| `FrogoButton` | `FrogoButton(text: String, onClick: () -> Unit, ...)` — Material 3 filled primary button |
| `FrogoOutlinedButton` | `FrogoOutlinedButton(text: String, onClick: () -> Unit, ...)` — Outlined secondary button |
| `FrogoIconButton` | `FrogoIconButton(icon: ImageVector, onClick: () -> Unit, ...)` — Accessible icon button |
| `FrogoFloatingActionButton` | `FrogoFloatingActionButton(icon: ImageVector, onClick: () -> Unit, ...)` and `FrogoExtendedFloatingActionButton(text: String, icon: ImageVector, onClick: () -> Unit, ...)` |

### Inputs & Selection Controls
| Widget | Signature Highlights |
| :--- | :--- |
| `FrogoTextField` | `FrogoTextField(value: String, onValueChange: (String) -> Unit, ...)` — Filled Material 3 text input |
| `FrogoOutlinedTextField` | `FrogoOutlinedTextField(value: String, onValueChange: (String) -> Unit, ...)` — Outlined Material 3 text input |
| `FrogoSearchBar` | `FrogoSearchBar(query: String, onQueryChange: (String) -> Unit, ...)` — Search input bar |
| `FrogoCheckbox` | `FrogoCheckbox(checked: Boolean, onCheckedChange: ((Boolean) -> Unit)?, ...)` |
| `FrogoRadioButton` | `FrogoRadioButton(selected: Boolean, onClick: (() -> Unit)?, ...)` |
| `FrogoSwitch` | `FrogoSwitch(checked: Boolean, onCheckedChange: ((Boolean) -> Unit)?, ...)` |
| `FrogoChip` | `FrogoChip(label: String, onClick: () -> Unit, ...)` — Assist / action chip |
| `FrogoFilterChip` | `FrogoFilterChip(selected: Boolean, onClick: () -> Unit, ...)` — Selectable filter chip |

### Containers, Media & Indicators
| Widget | Signature Highlights |
| :--- | :--- |
| `FrogoCard` | `FrogoCard(modifier, shape = CardDefaults.shape, colors = CardDefaults.cardColors(), ...)` |
| `FrogoElevatedCard` | `FrogoElevatedCard(modifier, shape = CardDefaults.elevatedShape, colors = CardDefaults.elevatedCardColors(), ...)` |
| `FrogoAvatar` / `FrogoCoilAvatar` | `FrogoAvatar(painter, initialText = "?", size = 40.dp, ...)` and Coil 3 `FrogoCoilAvatar(imageUrl, initialText = "?", size = 40.dp, ...)` |
| `FrogoBadge` | `FrogoBadge(count: Int, modifier, content: @Composable () -> Unit)` — Numeric badge wrapper |
| `FrogoIcon` | Overloads for `imageVector: ImageVector` and `painter: Painter` with `contentDescription` and `tint` |
| `FrogoImage` | Overloads for `painter: Painter` and `bitmap: ImageBitmap` with `contentScale`, `alpha`, `colorFilter` |
| `FrogoDivider` / `FrogoVerticalDivider` | Horizontal and vertical Material 3 dividers with `thickness` and `color` |
| `FrogoSpacer` | `FrogoSpacer`, `FrogoSpacerHeight`, `FrogoSpacerWidth`, plus presets `FrogoSpacerSmallHeight`, `FrogoSpacerMediumHeight`, `FrogoSpacerLargeHeight`, `FrogoSpacerSmallWidth`, `FrogoSpacerMediumWidth`, `FrogoSpacerLargeWidth` |
| `FrogoCircularProgress` | Indeterminate and determinate (`progress: Float`) circular progress indicators |
| `FrogoLinearProgress` | Indeterminate and determinate (`progress: Float`) linear progress indicators |
| `FrogoLoadingIndicator` | `AndroidView` wrapper hosting all 28 `FrogoLoadingIndicatorView` styles (`indicatorName = "BallPulseIndicator"`, `indicatorColor`, `size = 48.dp`) |

---

## Practical Usage Example

```kotlin
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.padding
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.Notifications
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import com.frogobox.composeui.widget.FrogoBadge
import com.frogobox.composeui.widget.FrogoButton
import com.frogobox.composeui.widget.FrogoCoilAvatar
import com.frogobox.composeui.widget.FrogoDivider
import com.frogobox.composeui.widget.FrogoElevatedCard
import com.frogobox.composeui.widget.FrogoIcon
import com.frogobox.composeui.widget.FrogoOutlinedButton
import com.frogobox.composeui.widget.FrogoOutlinedTextField
import com.frogobox.composeui.widget.FrogoSpacerMediumHeight
import com.frogobox.composeui.widget.FrogoSpacerSmallWidth
import com.frogobox.composeui.widget.FrogoSwitch

@Composable
fun ProfileSettingsCard(
    avatarUrl: String,
    unreadCount: Int,
    onSave: (String, Boolean) -> Unit
) {
    var displayName by remember { mutableStateOf("") }
    var notificationsEnabled by remember { mutableStateOf(true) }

    FrogoElevatedCard(modifier = Modifier.fillMaxWidth().padding(16.dp)) {
        Column(modifier = Modifier.padding(16.dp)) {
            Row(verticalAlignment = Alignment.CenterVertically) {
                FrogoCoilAvatar(imageUrl = avatarUrl, initialText = "FA", size = 48.dp)
                FrogoSpacerSmallWidth()
                FrogoBadge(count = unreadCount) {
                    FrogoIcon(
                        imageVector = Icons.Default.Notifications,
                        contentDescription = "Notifications"
                    )
                }
            }

            FrogoSpacerMediumHeight()
            FrogoDivider()
            FrogoSpacerMediumHeight()

            FrogoOutlinedTextField(
                value = displayName,
                onValueChange = { displayName = it }
            )

            FrogoSpacerMediumHeight()

            FrogoSwitch(
                checked = notificationsEnabled,
                onCheckedChange = { notificationsEnabled = it }
            )

            FrogoSpacerMediumHeight()

            Row {
                FrogoButton(
                    text = "Save",
                    onClick = { onSave(displayName, notificationsEnabled) }
                )
                FrogoSpacerSmallWidth()
                FrogoOutlinedButton(text = "Reset", onClick = { displayName = "" })
            }
        }
    }
}
```

---

## Related Pages

- [Frogo Compose: Architecture & Theme](Frogo-Compose-Architecture)
- [Frogo Compose: Material 3 Templates](Frogo-Compose-Templates)
- [Frogo Compose: Lists & Media](Frogo-Compose-Lists-and-Media)
- [Frogo Compose: Animations & Loaders](Frogo-Compose-Animations-and-Loaders)
