# Paint JavaFX

A drawing app for geometric figures, written in Java. It keeps the figure logic completely separate from JavaFX, so the model never touches the UI toolkit.

![Paint JavaFX with four figures, one lightened and one darkened](docs/screenshot.png)

Object-Oriented Programming project at [ITBA](https://www.itba.edu.ar/). The interface is in Spanish.

## Features

- **Draw** rectangles, squares, circles and ellipses.
- **Edit** by selecting, moving, deleting, and changing fill color and border style.
- **Copy formatting** from one figure to another.
- **Apply effects:** lighten, darken, and horizontal or vertical mirror.
- **Transform:** split a figure by width or height, duplicate it, or shift it.

## Run it

You need **JDK 25** and the [JavaFX SDK](https://gluonhq.com/products/javafx/). The code runs statements before `super(...)`, which older JDKs reject or offer only as a preview feature.

Set `JAVAFX` to the SDK's `lib` folder, then:

```bash
javac --module-path "$JAVAFX" --add-modules javafx.controls -encoding UTF-8 -d build $(find src -name "*.java")
java --module-path "$JAVAFX" --add-modules javafx.controls -cp build src.frontend.AppLauncher
```

## Architecture

| Package | Role |
| --- | --- |
| `backend` | Canvas state and the interfaces figures rely on, such as `Drawable` and `Movable` |
| `backend/model` | Figures, borders, colors and effects |
| `frontend` | JavaFX window, tools and mouse handling |

Figures draw through the `DrawingContext` interface. `JavaFXDrawingContext` is the only class that translates those calls to JavaFX.

## Authors

Mateo Andrioli, Santino Giambelluca, Franco Pedretti and Ignacio Andreotti.

## License

[MIT](LICENSE.md)
