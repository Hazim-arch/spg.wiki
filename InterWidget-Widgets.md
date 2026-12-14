## InterWidgets

Non-visual or controller-style components inheriting from `InterWidgets` (`YAML` and `Settings`), designed to manage state, configuration, and widget property bindings without rendering directly to the screen.

---

### `YAML`

A YAML file helper (`YAML -> InterWidgets`) supporting full-file load/save with safe defaults and slash-path / `=` entry helpers.

* **Constructor:** `__init__(self, uid: str = "yaml", filepath: str = "YAML.yaml")`
* **File Operations:**
  * `load(self, default: dict | None = None) -> dict` — reads YAML from `filepath`, writing and returning `default` if missing, empty, non-dict, or on error
  * `save(self, data: dict) -> bool` — creates parent directories if needed and writes `data` with `yaml.safe_load`-compatible `yaml.dump`
* **Entry & Property Helpers:**
  * `get(self, entry: str, default: Any = None) -> Any` — traverses nested keys using slash paths (such as `"theme/mode"`) and returns `default` if missing
  * `add(self, entry: str) -> bool` — parses `"path/to/key=value"`, creates intermediate dicts if needed, parses the value, and saves
  * `remove(self, entry: str) -> bool` — removes a key (optionally checking `"key=value"` first) and saves
  * `data` (`dict[str, Any]` property) — returns the current dict contents from disk

---

### `Settings`

A declarative YAML-backed settings and widget-binding controller (`Settings -> InterWidgets`) built on top of `YAML`.

* **Constructor:** `__init__(self, uid, schema: dict[str, dict[str, Any]], filepath: str = "settings.yml", defaults: dict[str, str] | None = None) -> None`
* **Public API:**
  * `switch(self, group: str, option: str) -> None` — switches `group` to `option`, applies bound rules (with animation when allowed), and persists via `self._yaml.add(...)`
  * `toggle(self, group: str) -> str` — cycles to the next option in `group`, calls `switch(...)`, and returns the new option name
  * `get(self, group: str) -> str | None` — returns the active option name for `group`
  * `bind(self, group: str, option: str, *, target=None, targets=None, property: str, value: Any, animation: bool = False, duration: float = 0.25) -> Settings` — attaches a rule to an option, applies it immediately if active, and returns `self` for chaining

---

### `Event`

Static event and delayed-callback helpers (`Event -> InterWidgets`) for handling mouse clicks, widget hits, and one-shot background timers.

* **Constructor:** `__init__(self, uid: str = "event")`
* **Static Methods:**
  * `on_mouse_down(event: py.event.Event, callback: Callable) -> bool` — triggers `callback()` on left mouse button down (`button == 1`) and returns `True` if matched
  * `on_click(event: py.event.Event, widget, callback: Callable) -> bool` — triggers `callback()` when left-clicking inside `widget.rect` and returns `True` if matched
  * `after(seconds: float, callback: Callable) -> None` — runs `callback()` after `seconds` on a daemon thread and logs any callback exception via `dev.error`

---

### `SGroup`

A widget-group helper (`SGroup -> InterWidgets`) for shifting or animating a collection of widgets together relative to a first-widget anchor.

* **Constructor:** `__init__(self, uid: str, widgets: list[Any] | tuple[Any, ...])`
* **Methods:**
  * `add(widget: Any)` — appends a widget to `self.widgets`
  * `move(dx: int, dy: int)` — offsets `rect.x` and `rect.y` for every widget with a `rect` attribute
  * `animated_move(target_center: tuple[int, int], duration: float = 0.6)` — computes the center delta from `self.widgets[0]` and queues `move_to(...)` on widgets that have both `animator` and `rect`

---

### `StateMachine`

A state controller (`StateMachine -> InterWidgets`) that manages named state actions, per-state widget cleanup on transitions, and callbacks that run across states.

* **Constructor:** `__init__(self, uid: str, states: Optional[dict[str, Callable[[], Any]]] = None, initial: Optional[str] = None, on_change: Optional[Callable[[str, str], None]] = None, app: Optional[Any] = None)`
* **Properties & Methods:**
  * `current` (`Optional[str]`) — returns the active state name
  * `add(name: str, action: Callable[[], Any]) -> None` — registers a named state callback (raises `ValueError` if duplicate)
  * `add_widget(state_name: str, widget: Renderable) -> None` — binds a widget to `state_name` and adds it to `app` if provided
  * `all_states_do(callback: Callable[[str], Any], expect: list[str] | str | None = None) -> None` — registers a callback run on state entry except for states listed in `expect`
  * `start() -> Any` — enters the initial state once
  * `to(name: str) -> Any` — transitions from the current state to `name`, running cleanup/on-change hooks, the new state's action, and global actions



## Example

```python
from spg import App, Label, StateMachine, Event
from spg.widgets.settings import Settings


class ThemeDemo(App):
    def __init__(self):
        super().__init__(title="Settings Demo", debug=True)
        self.fsm = StateMachine(
            "flow",
            states={
                "welcome": lambda: setattr(self.status, "text", "Welcome"),
                "ready": lambda: setattr(self.status, "text", "Ready!"),
            },
            initial="welcome",
            app=self,
        )
        self.fsm.start()
        Event.after(1.5, lambda: self.fsm.to("ready"))
        self.label = Label("greeting", "Hello", size=(240, 50), pos=(100, 100), color=(30, 30, 35), text_color=(240, 240, 240))
        self.add(self.label)

        schema = {
            "theme": {
                "dark": [],
                "light": [],
            }
        }
        self.settings = Settings("app_settings", schema=schema, filepath="settings.yml")
        self.settings.bind("theme", "dark", target=self.label, property="bg_color", value=(30, 30, 35), animation=True)
        self.settings.bind("theme", "light", target=self.label, property="bg_color", value=(235, 245, 235), animation=True)

    def events(self):
        import pygame as py
        if py.event.peek(py.KEYDOWN):
            for ev in py.event.get(py.KEYDOWN):
                if ev.key == py.K_t:
                    self.settings.toggle("theme")


ThemeDemo().run()
```