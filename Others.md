## Others

Supporting modules and utilities in SPG (`cfr.py`, `chatbot.py`, `context.py`, `format.py`, `helpers.py`, `logger.py`, and `widgettypes.py`) covering GPU/CPU compute kernels, LLM chat providers, global runtime context, structured output formatting, widget/app helpers, logging, and position/size/color types.

---

### `cfr.py` (Taichi Compute / Fast Rendering)

Initializes Taichi (`ti.vulkan` with fallback to `ti.cpu`, `offline_cache=True`) and provides decorators for accelerated kernels and helper functions.

* `init_cfr(gpu: bool = True) -> None` — initializes Taichi once globally
* `@CFR` — kernel decorator powered by Taichi (`_kernel_impl`) that resolves type hints and supports `self` (`ti.template()`)
* `@cfr_func` — decorator (`ti.func`) for helper functions callable inside `@CFR` kernels

---

### `chatbot.py` (`LLMProvider` & `ChatBot`)

Provides multi-provider LLM chat execution (synchronous and background-threaded asynchronous) with retry/fallback across providers.

* **Providers:**
  * `LLMProvider(name, model, api_key=None, base_url=None)` — base class with `format_request(...)` and `parse_response(...)`
  * `OpenRouterProvider(model, api_key)` — OpenRouter `/chat/completions` provider (with optional base64 PNG image input)
  * `GoogleProvider(model, api_key)` — Gemini `generateContent` API provider using `x-goog-api-key` header and optional inline PNG data
  * `OllamaProvider(model="qwen2.5:1.5b", vision_model="moondream:latest", base_url="http://127.0.0.1:11434")` — local Ollama `/api/chat` provider
* **`ChatBot(providers, system_prompt)`:**
  * `ask(msg, image_b64=None) -> bool` — starts a background daemon request when idle (`"idle"` -> `"loading"` -> `"ready"` or `"error"`)
  * `ask_sync(msg, image_b64=None) -> str` — runs provider execution synchronously without modifying async UI state
  * `last_msg() -> Optional[str]`, `current_state() -> str`, `last_error() -> Optional[str]` — state and response retrieval

---

### `context.py` (`ctx` / `_Context`)

Global singleton context (`ctx`) holding references to the active SPG `App` and the current frame's Pygame event.

* **Properties:** `app` (getter/setter; raises `RuntimeError` if unset), `has_app` (`bool`), `window` (`py.Surface`), `size` (`tuple[int, int]`), `event` (`Optional[py.event.Event]`)
* **Methods:** `set_event(event)` — updates the current event in `ctx`

---

### `format.py` (`Format`)

Pattern matcher and JSON extractor for validating or filtering nested dicts, lists, types, regexes, callables, or one-of schemas.

* **Constructor:** `Format(obj, pattern, *, required=False)`
* **Methods & Class/Static Helpers:**
  * `apply()` / `__call__()` — evaluates `pattern` against `obj` (raises `ValueError` if `required=True` and result is `None`, `{}`, or `[]`)
  * `Format.extract_json(text)` — extracts and parses the first balanced `{...}` JSON object from `text`
  * `Format.oneof(key, cases)` — matches dict sub-schemas based on `obj[key]`

---

### `helpers.py`

Convenience helpers for widget inspection, provider chain setup, and running an SPG app class.

* `exists(widget: str | Renderable) -> bool` — checks whether a widget or `uid` is registered in `ctx.app`
* `drawn(widget: str | Renderable) -> bool` — returns `True` if the widget exists and is currently in `ctx.app.widgets`
* `build_chain_from_file(path=".API.txt", system_prompt="") -> ChatBot` — reads env vars or a `.API.txt` config (`GEMINI_API_KEY`, `GEMINI_MODEL`, `OPENROUTER_API_KEY`, `OPENROUTER_MODEL`, `OLLAMA_HOST`, `OLLAMA_MODEL`) and builds a `ChatBot` with an Ollama fallback
* `run(SPG_app)` — instantiates and runs `SPG_app()`

---

### `logger.py`

Configures SPG's console and file logging (`log` and `dev` loggers) writing debug logs to `spg.log`.

* **Loggers:** `log` (`"spg"`, `INFO` console output) and `dev` (`"spg.dev"`, `DEBUG` if `SPG_LOG=debug` else `INFO`)
* **Functions:** `enable_debug()`, `disable_debug()`

---

### `widgettypes.py`

Defines widget type enums (`W`), geometry/color type aliases (`SizeSpec`, `PosSpec`, `ColorSpec`), anchor/size presets, and resolution/validation helpers.

* **Enum & Types:** `W` (`APP`, `WINDOW`, `LABEL`, `BUTTON`, `IMAGE`, `TEXT_BOX`, `BAR`, `LAYOUT`, `HBOX`, `VBOX`, `CANVAS`, `SIDEBAR`, `SEARCH_BAR`, `STATUS_HUD`, `BAR_GRAPH`, `VIDEO`, `SURFACE`, `TABS`, `EVENT`, `YAML`), `SizeSpec`, `PosSpec`, `ColorSpec`
* **Helpers:**
  * `resolve_pos(pos, widget_size=(0, 0), screen=None, container=None) -> tuple[int, int]` — resolves `(x, y)` or anchors (`"center"`, `"top"`, `"bottom"`, `"left"`, `"right"`, `"top left"`, `"top right"`, `"bottom left"`, `"bottom right"`)
  * `resolve_size(size, screen=None, container=None) -> tuple[int, int]` — resolves `(w, h)` or presets (`"full"`, `"half"`, `"quarter"`)
  * `resolve_color(color, fallback=None) -> py.Color`
  * `validate_uid(uid, taken: set) -> None`

---

## Example

```python
from spg import App, Label, ctx
from spg.helpers import exists, drawn
from spg.widgettypes import resolve_pos


class HelpersAndContextDemo(App):
    def __init__(self):
        super().__init__(title="Others Demo", debug=True, size=(800, 600))
        badge_size = (220, 44)
        badge_pos = resolve_pos("top right", badge_size)
        self.badge = Label("top_badge", "ctx + helpers", size=badge_size, pos=badge_pos)
        self.add(self.badge)

        print("Exists:", exists("top_badge"), "Drawn:", drawn("top_badge"))
        print("Window size from ctx:", ctx.size)


HelpersAndContextDemo().run()
```