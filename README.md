# Treasure Hunt CR

Juego de exploración en consola desarrollado en Java con Apache NetBeans, para el curso Programación I de la Universidad Latina de Costa Rica.

El jugador recorre un mapa de 8x8, busca 5 tesoros ocultos y debe llegar a la salida con al menos una de sus 3 vidas.

## Funciones

- Registrar, listar, buscar, modificar y eliminar jugadores (máximo 20).
- Jugar partidas en un mapa generado al azar.
- Ver el ranking de los mejores puntajes.
- Consultar las instrucciones y la información del juego.

## Requisitos

- JDK 26
- Apache NetBeans

## Cómo ejecutar

1. Descargue o clone este repositorio.
2. En NetBeans, elija **File > Open Project** y seleccione la carpeta del proyecto.
3. Presione **F6**. El juego se muestra en la ventana **Output**.

## Controles

| Tecla | Acción |
|---|---|
| W | Arriba |
| A | Izquierda |
| S | Abajo |
| D | Derecha |
| Q | Abandonar la partida |

Presione Enter después de cada tecla.

## Puntaje

| Evento | Efecto |
|---|---|
| Tesoro | +100 puntos |
| Trampa | -50 puntos y -1 vida |
| Victoria | +100 puntos |

## Estructura

| Clase | Función |
|---|---|
| `ProyectoJyS` | Inicia el programa |
| `MenuPrincipal` | Muestra el menú y atiende las opciones |
| `Juego` | Controla la partida |
| `Tablero` | Genera y muestra el mapa |
| `Jugador` | Guarda los datos de cada jugador |
| `GestorJugadores` | Administra los jugadores |
| `Ranking` | Ordena los jugadores por puntaje |

Los datos se guardan solo en memoria: se pierden al cerrar el programa.

## Integrantes

- Jefferson José Leiva Umaña
- Samuel Prokopiy Zuev Chaves

Profesor: Marlon Andrey Angulo Segura
https://github.com/jjeffersonfar2030-droid/TreasureHuntCR
