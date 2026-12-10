# Eight Off

Juego de cartas de un jugador para escritorio, inspirado en la variante Eight Off. El proyecto implementa el tablero, las reglas de movimiento y el historial de la partida con estructuras de datos propias.

## Problema y objetivo

El propósito es llevar una variante de solitario a una interfaz interactiva y practicar la separación entre reglas del juego, estado de la partida, cartas y presentación gráfica.

## Funcionalidades

- Distribuye una baraja entre ocho columnas, ocho celdas libres y cuatro fundaciones.
- Permite seleccionar y mover cartas mediante una interfaz JavaFX.
- Mantiene el estado de la partida por separado del controlador visual.
- Incluye historial navegable para revisar y restaurar estados anteriores.
- Presenta una pantalla de inicio y un tablero definido con FXML.

## Tecnologías

| Área | Tecnologías |
| --- | --- |
| Lenguaje | Java; el compilador Maven está configurado para Java 24. |
| Interfaz | JavaFX 17.0.6 y FXML. |
| Construcción | Maven. |
| Componentes declarados | ControlsFX y bibliotecas complementarias de JavaFX en `pom.xml`. |

## Arquitectura y estructura

`Juego.EightOff` y `EstadoJuego` representan reglas y estado; `EightOffController` conecta las acciones de interfaz con el juego. El mazo y las cartas se encuentran en `Cartas/`; las estructuras enlazadas que apoyan el historial están en `Listas/`.

```text
EigthOff/
├── pom.xml
└── src/main/
    ├── java/
    │   ├── Cartas/       # Cartas y mazo
    │   ├── Juego/        # Reglas, estado, historial y controladores
    │   └── Listas/       # Listas enlazadas
    └── resources/        # Vistas FXML, imágenes y fuentes
```

La interacción sigue este flujo:

```mermaid
flowchart LR
    U[Acción del jugador] --> C[EightOffController]
    C --> G[Reglas y estado]
    G --> H[Historial]
    G --> C
    C --> V[Tablero JavaFX]
```

Consulta el [POM](EigthOff/pom.xml), el [controlador del juego](EigthOff/src/main/java/Juego/EightOffController.java) y el [modelo de estado](EigthOff/src/main/java/Juego/EstadoJuego.java).

## Requisitos e instalación

Se requiere JDK 24 y Maven. Abre `EigthOff/pom.xml` en IntelliJ IDEA o importa el POM desde otro IDE compatible con Maven.

## Ejecución

La clase de entrada del código es `Juego.Main`. Ejecútala desde el IDE con el classpath de Maven resuelto.

El objetivo `javafx:run` del POM apunta a `HelloApplication`, que no se encuentra en el árbol fuente. Para lanzar la aplicación por Maven, primero hay que corregir esa clase principal en el POM.

## Pruebas

El POM declara JUnit 5, pero no se encontraron clases de prueba en `src/test`. No se afirma cobertura automatizada.

## Estado, autoría y licencia

Proyecto personal académico en evolución; no se identificó una demo web. El repositorio está bajo la cuenta `Dierik28`. No se encontró archivo de licencia.

