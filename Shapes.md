# Shapes

Renderable shape widgets in SPG for drawing lines, polygons, circles, ellipses, and polylines (`PolyLine`, `ShapePolygon`, `ShapeCircle`, `Ellipse`, `ShapeLine`).

---

## `PolyLine`

Draws open or closed connected line segments—or a filled polygon—from a sequence of `(x, y)` points.

* **Constructor:** `__init__(self, uid, points, color=(200, 200, 200), width=2, closed=False, fill=False)`
* **Key Attributes:** `points` (list of `(int, int)` tuples), `color`, `width`, `closed`, `fill`
* **Behavior:** Computes a bounding `py.Rect` from `points` and renders via `pygame.draw.polygon` (when `closed` is `True`) or `pygame.draw.lines` (when open)[cite: 13].

---

## `ShapePolygon`

Draws a regular `n`-sided polygon (or custom vertex list) with a progressive edge-by-edge birth animation and offscreen surface baking (`_baked`).

* **Constructor:** `__init__(self, uid, sides=3, radius=80, pos=("center", "center"), fill=None, outline_color=(0, 210, 255), outline_width=3, draw_duration=1.0, **kwargs)`
* **Properties & Attributes:**
  * `points` (`list[py.Vector2]`, readable and writable) — returns custom vertices if set via `points = ...`, otherwise computes regular polygon vertices around `rect.center`
  * `draw_progress` (`0.0` to `1.0`) and `draw_duration` — controls progressive outline reveal during `update(dt)`
  * `fill`, `outline_color`, `outline_width`, `radius`
* **Behavior:** Re-bakes onto an `SRCALPHA` surface during `draw_progress` animation or vertex updates[cite: 14].

---

## `ShapeCircle`

Draws a circle with an optional solid fill and border outline, keeping `center` synced if `rect` moves.

* **Constructor:** `__init__(self, uid: str, center: tuple[int, int], radius: int, color=(255, 255, 255), width=2, fill=None, pos_center_align: bool = True)`
* **Key Attributes:** `center` (`py.Vector2`), `radius`, `color`, `width`, `fill`
* **Behavior:** Aligns `rect` to `center` when `pos_center_align=True` or `topleft` when `False`; syncs `self.center = py.Vector2(self.rect.center)` on `update(dt)`[cite: 15].

---

## `Ellipse`

Draws an ellipse (outline or filled) fitted to a bounding box centered at `center` with `radius_x` and `radius_y`.

* **Constructor:** `__init__(self, uid, center, radius_x, radius_y, color=(200, 200, 200), width=2, fill=False)`
* **Key Attributes:** `color`, `width`, `fill`, `rect` (`py.Rect(cx - rx, cy - ry, 2 * rx, 2 * ry)`)
* **Behavior:** Renders via `pygame.draw.ellipse` using `0` width when `fill=True` or `self.width` when outlined[cite: 16].

---

## `ShapeLine`

Draws a rotating diameter line centered at `center` with configurable rotation speed or lockable rotation.

* **Constructor:** `__init__(self, uid: str, center: tuple[int, int], length: int, color=(255, 255, 255), width=2, stop_rotation=False)`
* **Key Attributes:** `center` (`py.Vector2`), `length`, `color`, `width`, `angle`, `speed` (default `1.0` rad/s), `stop_rotation`
* **Behavior:** Updates `self.angle` every frame unless `stop_rotation=True`, syncs `center` with `rect.center`, and draws from `center - length * dir` to `center + length * dir`[cite: 17].

---

## Example

```python
from spg import App
from spg.shapes import ShapePolygon, ShapeCircle, Ellipse, PolyLine, ShapeLine


class ShapesDemo(App):
    def __init__(self):
        super().__init__(title="Shapes Demo", debug=True)
        self.window.bg = (20, 24, 30)

        self.add(ShapePolygon("hex", sides=6, radius=70, pos=(200, 220)))
        self.add(ShapeCircle("orb", center=(420, 220), radius=50, color=(0, 255, 140), fill=(0, 90, 50)))
        self.add(Ellipse("oval", center=(620, 220), radius_x=70, radius_y=40, color=(255, 200, 80)))
        self.add(PolyLine("zigzag", points=[(150, 420), (260, 360), (370, 440), (480, 370)], color=(180, 220, 255), width=3))
        self.add(ShapeLine("spinner", center=(650, 420), length=45, color=(255, 110, 110), width=3))


ShapesDemo().run()
```