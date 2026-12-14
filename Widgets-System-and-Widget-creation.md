# Widget System

In SPG, every element inherits from either [**Renderable**](https://github.com/Hazim-arch/spg/blob/testing/src/spg/core/renderable.py) or [**InterWidgets**](https://github.com/Hazim-arch/spg/blob/testing/src/spg/core/interwidgets.py).

## Core Base Classes

### `Renderable`
Used for visual widgets that get drawn to the screen. It manages a `pygame.Rect` and `pygame.Surface` while providing built-in support for dirty rect tracking, rounded corners, animations (`self.animator`), and hover tooltips.

* **Constructor:** `Renderable(uid, rect=None, surface=None)` *(defaults to `DEFAULT_SIZE = (100, 50)` if no `rect` or `surface` is passed)*
* **Methods:**
  * `rounded(radius: int = 0) -> Renderable` — Applies a rounded corner radius to the widget (chainable).
  * `apply_rounded_corners(surf: py.Surface) -> py.Surface` — Clips any surface using the widget's cached rounded corner mask.
  * `style_tooltip(*, delay=None, **style)` — Customizes tooltip delay and appearance (`bg`, `fg`, `border`, `font_size`, `padding`, `radius`).
* **Properties:**
  * `pos -> tuple[int, int]` *(getter/setter)* — Top-left `(x, y)` coordinates of the widget.
  * `size -> tuple[int, int]` *(getter/setter)* — `(width, height)` dimensions of the widget.
  * `hovered -> bool` *(read-only)* — Returns `True` if the mouse cursor is over the widget's rect.
  * `tooltip -> str | None` *(getter/setter)* — Sets or clears the hover tooltip text.

### `InterWidgets`
Used for non-visual/logical components that need to exist inside the app loop without being rendered.

* **Constructor:** `InterWidgets(uid)` — Assigns a unique identifier (`self.uid`).

---

# Creating a Custom Widget

To create your own visual widget, subclass `Renderable` and override its lifecycle hooks:

* `bake(self)` — Render your widget's visuals onto `self.surface`.
* `handle_event(self, event: py.event.Event) -> None` — Process incoming Pygame events (clicks, key presses, etc.).
* `update(self, dt: float) -> None` — Run per-frame logic *(call `super().update(dt)` if using animations or tooltips)*.
* `resize(self, size: tuple[int, int]) -> None` — Handle window or widget resizing *(call `super().resize(size)` to reset the rounded corner mask)*.

> **Note on Internal Methods:** `Renderable` also includes internal helpers like `_get_rounded_surface()`, `_tick_tooltip(dt)`, and `_destroy_tooltip()`. You should avoid overriding or calling these directly unless modifying core rendering behavior.

### Example: Custom `ColorBox` Widget

```python
import pygame as py
from spg.core.renderable import Renderable


class ColorBox(Renderable):
    def __init__(self, uid: str, pos: tuple[int, int], size: tuple[int, int], color=(0, 180, 100)):
        super().__init__(uid, rect=py.Rect(*pos, *size))
        self.color = color
        self.bake()

    def bake(self):
        self.surface = py.Surface(self.size, py.SRCALPHA)
        self.surface.fill(self.color)
        self._dirty = False

    def handle_event(self, event: py.event.Event) -> None:
        if event.type == py.MOUSEBUTTONDOWN and self.hovered:
            self.color = (255, 100, 100)
            self.bake()
```
