# SPG (Simplified PyGame)

**SPG** is a lightweight Python library that adds ready-to-use UI widgets to Pygame while hiding repetitive setup and loop boilerplate.

> **Prerequisite:** Basic familiarity with Pygame is recommended before using SPG.

## Quickstart: Hello World

Here is a complete "Hello, World!" application:  

```python
from spg import App, Label, ctx


class HelloWorld(App):
    def __init__(self):
        super().__init__(title="Hello World", debug=True)

        self.text = Label(
            uid="hello_label",
            text="Hello, World!",
            size=(300, 100),
            pos=(ctx.size[0] // 2 - 150, ctx.size[1] // 2 - 50),
        )
        self.add(self.text)


HelloWorld().run()
```

### How It Works
* `super().__init__(title="Hello World", debug=True)` initializes the window, sets the title, and enables debug logging.
* `Label(...)` creates a text widget positioned at the center of the screen using the global context (`ctx`).
* `self.add(self.text)` registers the widget to be automatically updated and rendered.
* `HelloWorld().run()` handles the main game loop, event polling, and screen flipping behind the scenes.

---

## Why SPG? (Comparison)

Achieving the exact same result in standard Pygame requires managing initialization, font loading, manual rect positioning, and the entire event/render loop yourself:

```python
import pygame

pygame.init()

WIDTH, HEIGHT = 800, 600
screen = pygame.display.set_mode((WIDTH, HEIGHT), pygame.RESIZABLE)
pygame.display.set_caption("Hello World")

font = pygame.font.Font(None, 48)
text_surface = font.render("Hello, World!", True, (255, 255, 255))
text_rect = text_surface.get_rect(center=(WIDTH // 2, HEIGHT // 2))

running = True
while running:
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False

    screen.fill((30, 30, 30))
    screen.blit(text_surface, text_rect)
    pygame.display.flip()

pygame.quit()
```