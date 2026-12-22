# Paint JavaFX

Una aplicación para dibujar figuras geométricas, escrita en Java. La lógica de las figuras está separada por completo de JavaFX: el modelo no conoce la interfaz gráfica.

![Paint JavaFX con cuatro figuras, una aclarada y otra oscurecida](docs/screenshot.png)

Trabajo práctico de Programación Orientada a Objetos, [ITBA](https://www.itba.edu.ar/).

## Funciones

- **Dibujar** rectángulos, cuadrados, círculos y elipses.
- **Editar:** seleccionar, mover, borrar y cambiar el color de relleno o el tipo de borde.
- **Copiar el formato** de una figura a otra.
- **Aplicar efectos:** aclarar, oscurecer y espejar en horizontal o vertical.
- **Transformar:** dividir una figura a lo ancho o a lo alto, multiplicarla o trasladarla.

## Ejecutar

Necesitás **JDK 25** y el [SDK de JavaFX](https://gluonhq.com/products/javafx/). El código ejecuta sentencias antes de `super(...)`, algo que las versiones anteriores de Java rechazan u ofrecen solo como vista previa.

Definí `JAVAFX` con la ruta a la carpeta `lib` del SDK y después:

```bash
javac --module-path "$JAVAFX" --add-modules javafx.controls -encoding UTF-8 -d build $(find src -name "*.java")
java --module-path "$JAVAFX" --add-modules javafx.controls -cp build src.frontend.AppLauncher
```

## Arquitectura

| Paquete | Responsabilidad |
| --- | --- |
| `backend` | Estado del lienzo e interfaces que usan las figuras, como `Drawable` y `Movable` |
| `backend/model` | Figuras, bordes, colores y efectos |
| `frontend` | Ventana de JavaFX, herramientas y manejo del mouse |

Las figuras se dibujan a través de la interfaz `DrawingContext`. `JavaFXDrawingContext` es la única clase que traduce esas llamadas a JavaFX.

## Autores

Mateo Andrioli, Santino Giambelluca, Franco Pedretti e Ignacio Andreotti.

## Licencia

[MIT](LICENSE.md)
