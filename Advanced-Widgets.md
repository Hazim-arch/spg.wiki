## Advanced Widgets (Level 2)

Level 2 widgets inherit **2 levels deep** in the widget hierarchy (for example, subclassing a base widget that itself subclasses `Renderable` or another widget base).

---

### `SearchBar`

A composite search input with a background `Label`, a `TextBox` input field, and an expandable list of result widgets (`SearchBar -> Renderable` direct inheritance, composing child `Renderable` widgets)[cite: 18].

* **Constructor:** `__init__(self, uid, pos=(0, 0), size=(300, 40), placeholder: str = "Search...", color=(40, 40, 45), text_color=(250, 255, 255), font=None, on_search: Optional[Callable[[str], None]] = None)`
* **Result Management:**
  * `add_result(self, widget)` — appends a result widget, reflows layout vertically below the bar, and registers the widget with the active app if available
  * `clear_results(self) -> None` — removes all result widgets
  * `set_results_visible(self, visible: bool) -> None` — toggles visibility/interaction for `self.results`
* **Properties & Lifecycle:**
  * `children` — returns `[self.bg, self.input, *self.results]` so `App` traversal can walk child widgets
  * `handle_event`, `update`, `draw`, `draw_overlay`, and `resize` — forward lifecycle calls to `self.input` and (when visible) `self.results`[cite: 18]

---

### `Sidebar`

A vertical scrollbar / sidebar widget (`Sidebar -> Bar -> ...` inheritance chain) with a draggable scroll handle, track click jumping, and mouse-wheel scrolling[cite: 19].

* **Constructor:** `__init__(self, uid, pos=(0, 0), size=(THICKNESS, 300), color=(30, 30, 40), handle_color=(100, 100, 120), handle_round=6)`
* **Class Constants:** `THICKNESS = 20`, `HANDLE_MIN = 20`
* **Methods & Properties:**
  * `attach_content(self, content_height: int) -> None` — sets scrollable content height and recomputes handle size
  * `viewport_height` (`int`) and `scroll_y` (`int`) — read-only scroll metrics derived from `rect.height`, `content_height`, and `scroll_ratio`
  * `handle_event`, `resize`, `draw`, and `draw_overlay` — handle drag scrolling, track clicks, wheel scrolling, and rounded handle drawing[cite: 19]

---

### `StatusHUD`

A compact horizontal corner overlay (`StatusHUD -> HBox -> ...` inheritance chain) displaying live FPS and widget count[cite: 20].

* **Constructor:** `__init__(self, uid: str = "status_hud", pos=(10, 10), spacing: int = 8)`
* **Child Widgets:** `self.fps` (`Label`) and `self.count` (`Label`), added to the `HBox` layout
* **Behavior:** `update(self, dt: float)` reads `ctx._app` (if present) and updates FPS and widget count labels each frame[cite: 20]

---

## Example

```python
from spg import App, Label
from spg.widgets.search_bar import SearchBar
from spg.widgets.sidebar import Sidebar
from spg.widgets.status_hud import StatusHUD


class HudAndSearchDemo(App):
    def __init__(self):
        super().__init__(title="Level 2 Widgets Demo", debug=True)

        self.search = SearchBar("search", pos=(60, 60), size=(320, 42), on_search=self._on_search)
        self.sidebar = Sidebar("sidebar", pos=(760, 40), size=(20, 500))
        self.sidebar.attach_content(1200)
        self.hud = StatusHUD("hud", pos=(10, 10))

        self.add(self.search)
        self.add(self.sidebar)
        self.add(self.hud)

    def _on_search(self, query: str):
        self.search.clear_results()
        if query.strip():
            self.search.add_result(Label(f"res_{query}", f"Match: {query}", size=(320, 32), pos=(0, 0)))
            self.search.set_results_visible(True)


HudAndSearchDemo().run()
```