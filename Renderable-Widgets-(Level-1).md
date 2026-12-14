## Renderable Widgets (Level 1)

Level 1 widgets inherit directly from `Renderable` (or `InterWidgets` where noted for non-visual/group helpers in the batch), forming the primary UI and drawing components in SPG.

---

### `Window`

Manages the underlying Pygame display surface, clock, caption, background fill, and desktop size presets.

* **Constructor:** `__init__(self, uid: str = "window", title: str | None = None, size=None, bg=None)`
* **Desktop Presets (`size` string):** `"fullscreen"`, `"maximized"`, `"half"`, `"half left"`, `"half right"`, `"half top"`, `"half bottom"`
* **Properties & Methods:**
  * `size`, `width`, `height`, `screen`, `clock`, `title` (getter/setter), `bg` (getter/setter)
  * `fill(color=None)`, `flip()`, `close()`

---

### `VideoPlayer`

Wraps `pyvidplayer2.Video` inside a `Renderable` widget with playback controls, volume/path properties, resizing, and `Space` / `R` key handling.

* **Constructor:** `__init__(self, uid, video_path: str = "", size=(320, 240), pos=(0, 0), *, loop: bool = False, volume: float = 1.0)`
* **Playback & Lifecycle:** `play()`, `pause()`, `toggle_pause()`, `stop()`, `update(dt)`, `draw(screen)`, `resize(size)`, `close()`, `handle_event(event)`
* **Properties:** `video_filepath`, `video_volume`, `is_ended`

---

### `SGroup`

A lightweight grouping helper (`InterWidgets`) for moving or animating multiple widgets together using a shared offset or anchor delta.

* **Constructor:** `__init__(self, uid: str, widgets: list[Any] | tuple[Any, ...])`
* **Methods:** `add(widget)`, `move(dx, dy)`, `animated_move(target_center, duration=0.6)`

---

### `SVGImage`

Renders SVG files or XML strings onto a `py.Surface`, either via native Pygame shape primitives (`process=True`) or via `cairosvg` (`process=False`) for complex paths and gradients.

* **Constructor:** `__init__(self, uid: str, source: str | Path, size: tuple[int, int] = (24, 24), pos: tuple[int, int] = (0, 0), *, process: bool = True, color: Any | None = None)`
* **Properties & Methods:** `color` (aliased as `text_color`), `resize(size)`, `bake()`, `draw(screen)`

---

### `Surface`

A `Renderable` solid-color Pygame surface widget with `fill` property access and `draw` blitting.

* **Constructor:** `__init__(self, uid, size=(100, 100), pos=(100, 100), color=(100, 100, 100))`
* **Properties & Methods:** `fill` (getter/setter), `draw(screen)`

---

### `SubApp`

An embedded container widget with its own offscreen `SRCALPHA` surface, widget registry, relative mouse coordinate translation, and recursive `resize` propagation.

* **Constructor:** `__init__(self, uid: str, size: tuple[int, int], pos: tuple[int, int] = (0, 0))`
* **Methods & Properties:** `add(widget)`, `remove(widget)`, `add_widget`, `remove_widget`, `widgets`, `handle_event(event)`, `update(dt)`, `draw(screen)`, `draw_overlay(screen)`, `resize(size)`

---

### `HBox` & `VBox`

Horizontal and vertical layout containers (`HBox -> _Box -> Renderable`, `VBox -> _Box -> Renderable`) that arrange child widgets with configurable `spacing` and dynamically update container dimensions.

* **Constructors:** `HBox(uid, pos=(0, 0), spacing=None)` and `VBox(uid, pos=(0, 0), spacing=None)`
* **Methods & Properties:** `add(child)`, `remove(child)`, `reposition()`, `spacing` (getter/setter), `pos` (getter/setter), `handle_event`, `update`, `draw`, `draw_overlay`

---

### `Label`

A versatile text and box widget supporting horizontal alignment, text offsets, solid/gradient backgrounds (including 4-corner gradients), borders, corner radius, hover highlight, and frosted-glass blur.

* **Constructor:** `__init__(self, uid, text="", align="center", size=(100, 50), pos=(0, 0), *, font=None, color=None, gradient=None, gradient_dir="horizontal", text_color=None, text_size=20, border_color=None, border_width=2, border_radius=0, padding_x=10)`
* **Key Methods & Properties:** `bg_color`, `text_color`, `set_text_offset(dx, dy)`, `bake()`, `animation_highlight(enabled)`, `add_outer_border(...)`, `blur(...)`, `resize(size)`, `draw(screen)`

---

### `Image`

Loads raster images or inline/file SVGs (with a fallback surface if loading fails), supports scaling, rounded corners, click callbacks, and `color` updates for SVGs.

* **Constructor:** `__init__(self, uid, path: str | Path, size=None, pos=(0, 0), *, smooth: bool = True, callback: Callable | None = None, color: Any | None = None)`
* **Properties & Methods:** `color` (aliased as `text_color`), `resize(size)`, `handle_event(event)`, `draw(screen)`

---

### `Canvas`

A multi-layer drawing widget combining a static `base_surface` (text, grids, blits) with a `shape_animator` (`Animator`) for animated lines, rectangles, circles, triangles, polylines, polygons, and LaTeX surfaces.

* **Constructor:** `__init__(self, uid, size=(400, 300), pos=(0, 0), color=(255, 255, 255))`
* **Drawing & Lifecycle Methods:** `clear()`, `redraw_base()`, `line(...)`, `rectangle(...)`, `circle(...)`, `triangle(...)`, `polyline(...)`, `polygon(...)`, `latex(...)`, `blit(...)`, `text(...)`, `grids(...)`, `resize(size)`, `update(dt)`, `draw(screen)`, `draw_overlay(screen)`
---

## Example

```python
from spg import App, Label, Image, Canvas
from spg.widgets.layout import HBox, VBox


class Level1WidgetsDemo(App):
    def __init__(self):
        super().__init__(title="Level 1 Widgets Demo", debug=True)
        self.window.bg = (28, 30, 36)

        row = HBox("top_bar", pos=(30, 20), spacing=12)
        row.add(Label("title", "PRISM", size=(140, 40), text_size=24))
        row.add(Label("status", "Ready", size=(120, 40), border_color=(90, 200, 120)))

        col = VBox("side_panel", pos=(30, 80), spacing=10)
        col.add(Image("icon", "src/assets/logo.svg", size=(64, 64), color=(120, 255, 150)))

        canvas = Canvas("board", size=(460, 320), pos=(220, 80), color=(245, 245, 245))
        canvas.grids((40, 40), color=(220, 220, 220))
        canvas.line((40, 40), (260, 180), color=(20, 110, 220), width=3, duration=0.8)

        self.add(row)
        self.add(col)
        self.add(canvas)


Level1WidgetsDemo().run()
```