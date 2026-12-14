## `App`

The core application controller (`app.py`) that creates the SPG `Window`, initializes Pygame clipboard (`py.scrap`) and `ctx.app`, registers and queries widgets by `uid` (walking nested `children` and `items`), runs the frame/event/dirty-rect loop, and exposes subclassable hooks (`events`, `draw`, `resize`, `update`) along with helpers (`wait`, `rotate_widget`).

* **Constructor:** `__init__(self, title: str = "SPG", debug: bool = False, size=(800, 600))`
* **Key Attributes:**
  * `window` (`Window`), `clock` (`py.time.Clock`), `target_fps` (default `60`), `state` (optional state machine / object with `.start()`), `widgets` (`list[Renderable]` property), and `delayed_tasks` (`list`)
* **Widget Registry & Lookup:**
  * `add(widget)` / `add_widget(widget)` — adds a widget to `self._widgets` and registers it (and nested children/items) by `uid`
  * `remove(widget)` / `remove_widget(widget)` — removes a widget and unregisters its `uid` tree
  * `register(widget)` — registers a widget and its descendants by `uid` without adding it to `self._widgets`
  * `get(uid, cls=None)` / `get_widget(uid, cls=None)` — retrieves a registered `Renderable` or `InterWidgets` object by `uid` (optionally type-checking against `cls`)
* **Lifecycle & Dirty-Rect Rendering:**
  * `run()` — starts `self.state.start()` if present, runs initial `resize(self.window.size)`, and drives event polling, `handle_event`, `delayed_tasks`, `update(dt)`, `collect_dirty_rects(...)`, `draw()`, and `present_dirty(dirty_rects)` (or full redraw on `VIDEORESIZE`)
  * `collect_dirty_rects(widgets=None, extra_rects=(), *, clear_dirty=True)` — gathers clipped dirty rects, previous rects when widgets move, and active animation `render_rect()` areas
  * `present_dirty(dirty_rects)` — calls `pygame.display.update(dirty_rects)` when non-empty
* **Hooks & Utilities:**
  * `events()`, `draw()`, `resize(size)`, `update(dt)` — lifecycle methods to override in an `App` subclass
  * `wait(seconds, callback)` — schedules a non-blocking callback after `seconds` during `run()`
  * `rotate_widget(widget, angle)` — rotates `widget.surface` around its center and updates `widget.rect` and `_dirty`

---

## Example

```python
from spg import App, Label


class CounterApp(App):
    def __init__(self):
        super().__init__(title="App Demo", debug=True, size=(800, 600))
        self.window.bg = (22, 24, 30)
        self.label = Label("status", "Starting...", size=(260, 48), pos=(270, 120))
        self.add(self.label)
        self.wait(1.0, self._mark_ready)

    def _mark_ready(self):
        self.get("status", Label).text = "Ready!"
        self.label.bake()

    def resize(self, size):
        w, h = size
        self.label.pos = (w // 2 - self.label.rect.width // 2, h // 2 - self.label.rect.height // 2)


CounterApp().run()
```