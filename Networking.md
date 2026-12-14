# Networking

Networking using FastAPI, Uvicorn, and Python `requests` (`network.py`), providing a retry-enabled HTTP client (`Request`) and a FastAPI/Uvicorn server wrapper (`Server`) with UI-thread callbacks[cite: 12].

---

## `Request`

A lightweight HTTP client wrapper around `requests.Session` with automatic retries (`urllib3.util.retry.Retry`), configurable timeouts, context manager support, and background-thread requests that dispatch `on_done` callbacks onto the SPG UI thread via `ctx.app.wait(0.0, ...)`[cite: 12].

* **Constructor:** `__init__(self, server_address: str, default_timeout: float = 10.0, max_retries: int = 3, backoff_factor: float = 0.5) -> None`
* **Lifecycle & Context Manager:**
  * `__enter__(self) -> Self` and `__exit__(self, exc_type, exc_val, exc_tb) -> None` — manage the `requests.Session` lifecycle inside a `with` block
  * `close(self) -> None` — closes the underlying `requests.Session`
* **Synchronous Methods:**
  * `get(self, end_point: str, params: QueryParams | None = None, headers: Headers | None = None, time_out: float | None = None) -> JsonValue`
  * `post(self, end_point: str, payload: JsonDict | list[Any] | None = None, headers: Headers | None = None, time_out: float | None = None) -> JsonValue`
  * `put(self, end_point: str, payload: JsonDict | list[Any] | None = None, headers: Headers | None = None, time_out: float | None = None) -> JsonValue`
  * `delete(self, end_point: str, params: QueryParams | None = None, headers: Headers | None = None, time_out: float | None = None) -> JsonValue`
* **Asynchronous (Non-Blocking) Methods:**
  * `get_async(self, end_point: str, on_done: ResponseCallback | None = None, params: QueryParams | None = None, headers: Headers | None = None, time_out: float | None = None) -> threading.Thread`
  * `post_async(self, end_point: str, payload: JsonDict | list[Any] | None = None, on_done: ResponseCallback | None = None, headers: Headers | None = None, time_out: float | None = None) -> threading.Thread`
  * `put_async(self, end_point: str, payload: JsonDict | list[Any] | None = None, on_done: ResponseCallback | None = None, headers: Headers | None = None, time_out: float | None = None) -> threading.Thread`
  * `delete_async(self, end_point: str, on_done: ResponseCallback | None = None, params: QueryParams | None = None, headers: Headers | None = None, time_out: float | None = None) -> threading.Thread`[cite: 12]

---

## `Server`

A lightweight `FastAPI` and `uvicorn` wrapper designed for SPG applications, exposing `self.app`, route decorators, optional CORS middleware, background daemon thread execution so `App.run()` is not blocked, and a UI-thread callback helper[cite: 12].

* **Constructor:** `__init__(self, title: str = "SPG Server", host: str = "127.0.0.1", port: int = 8000, enable_cors: bool = True) -> None`
* **Properties:**
  * `url -> str` — base HTTP URL (for example, `"http://127.0.0.1:8000"`)
  * `running -> bool` — `True` if the background server thread is alive
* **Route Decorators:**
  * `get(self, path: str, **kwargs: Any)` — registers an HTTP `GET` endpoint on `self.app`
  * `post(self, path: str, **kwargs: Any)` — registers an HTTP `POST` endpoint on `self.app`
  * `put(self, path: str, **kwargs: Any)` — registers an HTTP `PUT` endpoint on `self.app`
  * `delete(self, path: str, **kwargs: Any)` — registers an HTTP `DELETE` endpoint on `self.app`
* **Lifecycle & UI Bridge:**
  * `start(self, background: bool = True, log_level: str = "warning") -> Self` — starts Uvicorn in a daemon thread (`background=True`) or blocking (`background=False`)
  * `stop(self) -> None` — sets `should_exit = True` on Uvicorn and joins the background thread
  * `__enter__(self) -> Self` and `__exit__(self, exc_type, exc_val, exc_tb) -> None` — starts the server in the background on entry and stops it on exit
  * `on_ui_thread(fn: Callable[[], Any]) -> None` — schedules `fn` on the SPG UI thread via `ctx.app.wait(0.0, fn)` when an app is active[cite: 12]

---

## Example

```python
from spg.network import Request, Server

server = Server(title="PRISM Local API", host="127.0.0.1", port=8000)


@server.get("/health")
def health():
    return {"status": "ok"}


server.start(background=True)

with Request(server.url) as client:
    client.get_async("/health", on_done=lambda data: print("Health:", data))
```