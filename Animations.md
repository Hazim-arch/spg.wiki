# Animations

Every `Renderable` widget includes an `Animator` instance at `widget.animator`. In `animation.py`, there are **18** `Animation` subclasses plus the `Animation` base class and the `Animator` manager class.

---

## `Animation` (Base Class)

The base class for all one-shot, sticky, and continuous animations.

* **Constructor:** `__init__(self, target: Any)` — stores `self.target` (the widget being animated).
* **Class Attribute:** `_bake_on_finish: bool = False` — when `True`, `finish()` renders one final time onto `target.base_surface` if present.
* **Methods:**
  * `update(self, dt: float) -> bool` — advances the animation by `dt` seconds; return `True` when finished or `False` to keep running.
  * `render(self, screen: py.Surface) -> None` — draws the animation frame onto `screen`.
  * `finish(self) -> None` — called when `update()` returns `True`; snaps/bakes final state if configured.
  * `needs_redraw(self) -> bool` — returns `True` if visible pixels or widget properties changed this frame.
  * `render_rect(self) -> py.Rect | None` — returns an extra screen `py.Rect` drawn outside `target.rect`, or `None` if drawing stays within `target.rect`.

---

## `Animator` (Per-Widget Manager)

Attached to every `Renderable` widget as `widget.animator` to queue, run, and render active animations.

* **Constructor:** `__init__(self, target: Any)` — initializes `self.target` and an empty active animation list.
* **Methods:**
  * `fade_in(self, duration: float = 0.2, color: ColorSpec = (0, 0, 0)) -> None` — queues `AlphaFade(target, 0.0, 1.0, duration)` to fade the widget in.
  * `fade_out(self, duration: float = 0.2, color: ColorSpec = (0, 0, 0)) -> None` — queues `AlphaFade(target, 1.0, 0.0, duration)` to fade the widget out.
  * `fade_tint_in(self, duration: float = 0.2, color: ColorSpec = (0, 0, 0)) -> None` — queues `Fade(target, 1.0, 0.0, duration, color)` to fade a color overlay tint out.
  * `fade_tint_out(self, duration: float = 0.2, color: ColorSpec = (0, 0, 0)) -> None` — queues `Fade(target, 0.0, 1.0, duration, color)` to fade a color overlay tint in.
  * `flash(self, duration: float = 0.15, color: ColorSpec = (255, 255, 255)) -> None` — queues a one-shot `Pulse` flash overlay.
  * `move_to(self, to: tuple[int, int], duration: float = 0.3) -> None` — queues a cubic ease-out `Translate` to `to`.
  * `highlight_on_hover(self, color: ColorSpec = (255, 255, 255), max_alpha: float = 0.35, speed: float = 6.0) -> None` — replaces any existing `HoverHighlight` and attaches a hover-driven tint animation.
  * `stop_hover_highlight(self) -> None` — removes any active `HoverHighlight` animation.
  * `clear(self) -> None` — removes all active animations.
  * `change_color(self, obj: str, end_color: ColorSpec, duration: float = 0.3) -> None` — queues `ChangeColor` to interpolate attribute `obj` on `target`.
  * `add(self, animation: Animation) -> Animation` — appends a custom or pre-built `Animation` instance and returns it.
  * `remove(self, animation: Animation) -> None` — removes a specific `Animation` instance if present.
  * `update(self, dt: float) -> None` — updates active animations, calls `finish()` on completed ones, prunes finished one-shots, and marks `target._dirty = True` when a redraw is needed.
  * `render(self, screen: py.Surface) -> None` — renders all currently active animations onto `screen`.

---

## Built-In `Animation` Subclasses

| Class | Behavior | Key Parameters | Loop / Finish |
| :--- | :--- | :--- | :--- |
| `Fade` | Blits a fading solid-color overlay over `target.rect` | `target, a0, a1, duration, color=(0, 0, 0)` | One-shot (`t >= duration`) |
| `AlphaFade` | Smoothly drives `target._alpha` (`0`–`255`) and snaps on `finish()` | `target, a0, a1, duration=0.3` | One-shot (`p >= 1.0`) |
| `HoverHighlight` | Smoothly blends a tint overlay based on `target.hovered` | `target, color=(255, 255, 255), max_alpha=0.35, speed=6.0` | Sticky (`False`) |
| `Translate` | Ease-out cubic move of `target.rect.topleft` | `target, to, duration=0.3` | One-shot (`p >= 1.0`) |
| `Pulse` | Quick decaying color flash over `target.rect` | `target, color=(255, 255, 255), duration=0.15` | One-shot (`t >= duration`) |
| `Line` | Animates a line segment from `start_pos` toward `end_pos` | `target, start_pos, end_pos, color, duration=0.15, width=2` | One-shot (`_bake_on_finish = True`) |
| `Rect` | Expands a rectangle from `top_left` toward `bottom_right` | `target, top_left, bottom_right, color, duration=0.15, width=2` | One-shot (`_bake_on_finish = True`) |
| `Triangle` | Draws a triangle sequentially across its three sides | `target, pointA, pointB, pointC, color, duration=0.15, width=2` | One-shot (`_bake_on_finish = True`) |
| `Circle` | Grows a circle's radius from `1` up to `radius` | `target, center, radius=10, color, duration=0.15, width=2` | One-shot (`_bake_on_finish = True`) |
| `PolyLine` | Progressively draws connected line segments along `points` | `target, points, color, duration=0.3, width=2` | One-shot (`_bake_on_finish = True`) |
| `Polygon` | Progressively draws a closed polygon (by `sides`/`radius` or `_points`) | `target, center, radius=10, sides=5, color, duration=0.3, width=2, _points=None` | One-shot (`_bake_on_finish = True`) |
| `Point` | Pops in a filled circle with a `(40, 90, 180)` outline | `target, center, radius=5, color, duration=0.2` | One-shot (`_bake_on_finish = True`) |
| `MathTexWrite` | Traces glyph outlines first, then fades in the rendered math surface | `target, surface, pos, duration=1.2` | One-shot (`_bake_on_finish = True`) |
| `TypewriterReveal` | Reveals `full_text` character by character using `target._font(...)` | `target, full_text, pos, color, size=20, font_name="Arial", speed=0.03, center=False` | One-shot (`_bake_on_finish = True`) |
| `Orbit` | Orbits `target.rect.center` around `center` at `radius` and `speed` | `target, center=(0, 0), radius=50.0, speed=2.0, initial_angle=0.0` | Continuous (`False`) |
| `ChangeColor` | Lerps RGB channels on `getattr(target, obj)` and calls `bake()` if present | `target, obj, end_color, duration=0.3, start_color=None` | One-shot (`t >= duration`) |
| `ColorLift` | Smoothly blends `target[obj]` between base color and `lift_color` via `active_check` or `hovered` | `target, obj, lift_color, speed=6.0, active_check=None` | Sticky (`False`) |
| `ContinuousSpin` | Draws a continuously rotating line centered at `target.rect.topleft + center` | `target, center=(0, 0), radius=20, color, speed=2.0, width=2` | Continuous (`False`) |

---

## Example: Built-In & Custom Animations

```python
import math
from spg.core.animation import Animation, ContinuousSpin

widget.animator.fade_in(0.4)
widget.animator.add(ContinuousSpin(widget, center=(50, 50), radius=28, speed=3.0))


class Bob(Animation):
    def __init__(self, target, amplitude: float = 6.0, speed: float = 4.0):
        super().__init__(target)
        self.base_y = target.rect.y
        self.amplitude = amplitude
        self.speed = speed
        self._t = 0.0

    def update(self, dt: float) -> bool:
        self._t += dt
        self.target.rect.y = int(self.base_y + self.amplitude * math.sin(self._t * self.speed))
        self.target._dirty = True
        return False


widget.animator.add(Bob(widget))
```