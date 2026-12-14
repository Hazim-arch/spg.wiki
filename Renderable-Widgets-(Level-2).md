## Renderable Widgets (Level 2)

Level 2 renderable widgets inherit **2 levels deep** (`Widget -> Label -> Renderable`), extending `Label` with container bars, buttons, text input fields, and character-by-character typewriter text (`Bar`, `Button`, `TextBox`, `Typewriter`).

---

### `Bar`

A `Label`-backed bar container (`Bar -> Label -> Renderable`) that arranges child widgets horizontally or vertically with `"left"`, `"right"`, `"center"`, `"top"`, or `"bottom"` alignment and per-item padding.

* **Constructor:** `__init__(self, uid, first_item=None, size=(0, 50), pos=(0, 0), align="left", **kwargs)` — supports size presets (`"top"`, `"bottom"`, `"left"`, `"right"`) using `THICKNESS = 50` or resolved `(w, h)` tuples
* **Item & Layout Methods:** `add_item(item, align=None, padding=0)`, `remove_item(item)`, `children()`
* **Lifecycle Methods:** `handle_event(event)`, `update(dt)`, `draw(screen)`, `draw_overlay(screen)`, `resize(size)`
---

### `Button`

A clickable `Label` widget (`Button -> Label -> Renderable`) supporting click callbacks, chainable setup, and optional press/release background color highlighting

* **Constructor:** `__init__(self, uid, text="", function=None, size=(120, 40), pos=(0, 0), **kwargs)`
* **Methods:**
  * `on_click(fn) -> Button` — sets `self.callback` and returns `self` for chaining
  * `highlight(color) -> Button` — enables press/release background color highlighting and returns `self`
  * `handle_event(event)` — fires `self.callback` on left click inside `self.rect` when `self.enabled` is `True`

---

### `TextBox`

An interactive `Label`-based text input field (`TextBox -> Label -> Renderable`) with focus/unfocus color animation, `Backspace`, `Enter` submission (`on_submit`), `Escape` unfocus, `Ctrl+V` clipboard paste, and input/highlight toggles.

* **Constructor:** `__init__(self, uid, text="", align="center", size=(200, 40), pos=(0, 0), *, on_submit=None, placeholder="", font=None, text_color=None, max_length=64, **kwargs)`
* **Methods & Attributes:**
  * `get_input() -> str` — returns the current `self.text` value
  * `disable_input(enable=True)` — toggles `self.DISABLE`
  * `disable_input_highlight(enable=False)` — toggles `self.input_highlight`
  * Key state attributes include `active`, `max_length`, and `placeholder`

---

### `Typewriter`

A `Label` subclass (`Typewriter -> Label -> Renderable`) that reveals `full_text` one character at a time over `update(dt)` at `speed` seconds per character.

* **Constructor:** `__init__(self, uid, full_text: str, size, pos, speed=0.04, **kwargs)`
* **Attributes & Lifecycle:** `full_text`, `speed`, `timer`, `char_index`, `is_finished`, and `update(dt)`

---

## Example

```python
from spg import App
from spg.widgets.bar import Bar
from spg.widgets.button import Button
from spg.widgets.text_box import TextBox
from spg.widgets.Typewriter import Typewriter


class Level2ControlsDemo(App):
    def __init__(self):
        super().__init__(title="Level 2 Widgets Demo", debug=True)
        self.window.bg = (24, 26, 32)

        self.top_bar = Bar("top_bar", size="top", pos=(0, 0), color=(38, 42, 52))
        self.top_bar.add_item(Button("quit_btn", "Quit", function=lambda: setattr(self.window, "running", False), size=(90, 36)), align="right", padding=7)

        self.prompt = Typewriter("intro", "Enter a topic for PRISM...", size=(360, 40), pos=(80, 110), speed=0.03)
        self.box = TextBox("topic_input", size=(320, 42), pos=(80, 170), placeholder="Topic...", on_submit=self._on_submit)
        self.submit_btn = Button("go_btn", "Go", function=lambda: self._on_submit(self.box.get_input()), size=(90, 42), pos=(415, 170)).highlight((70, 160, 95))

        self.add(self.top_bar)
        self.add(self.prompt)
        self.add(self.box)
        self.add(self.submit_btn)

    def _on_submit(self, value: str):
        print("Submitted:", value)


Level2ControlsDemo().run()
```