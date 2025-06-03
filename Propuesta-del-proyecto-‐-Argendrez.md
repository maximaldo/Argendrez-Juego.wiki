## 1. Introducción
El objetivo de este proyecto es desarrollar un videojuego de ajedrez en línea en 2D, que permita a dos jugadores conectarse y jugar siguiendo las reglas oficiales. Se incluirán funcionalidades como el movimiento de piezas, la detección de jaque mate o empate, la posibilidad de crear y unirse a salas de juego, y un chat simple para la comunicación durante la partida.


## 1.1 Objetivo
Crear un videojuego de ajedrez en línea 2D donde dos jugadores puedan conectarse desde sus computadoras y jugar respetando las reglas oficiales.

## 1.2 Alcance
El videojuego será desarrollado en Java, utilizando herramientas como Eclipse o IntelliJ con LibGDX para la interfaz gráfica. Se empleará programación sobre redes para la conexión entre jugadores.


## El proyecto incluirá:

Partidas entre dos jugadores conectados por red.
Interfaz gráfica amigable con un menú previo al inicio de la partida.
Un sistema básico para elegir nombre de usuario y conectarse.
Un chat dentro de la partida para comunicarse con el oponente.
Un nuevo modo de juego basado en el ajedrez cotidiano.
Por el momento, no se incluirán opciones para jugar contra la computadora ni funciones avanzadas como rankings o torneos.

## 2. Descripción de la Propuesta
## 2.1 Apartado de Investigación y Desarrollo
Previo a la programación, se realizará una etapa de investigación para comprender:

Reglas y movimientos del ajedrez, incluyendo situaciones especiales.
Manejo de interfaces gráficas en Java con LibGDX.
Programación en red para conectar dos jugadores y mantener actualizada la partida.
Ejemplos y buenas prácticas en el desarrollo de videojuegos simples en Java.
Esta investigación permitirá definir una estructura de clases y métodos para construir el juego de forma ordenada y eficiente.

## 2.2 Apartado del Diseño del Juego (Game Design)
El diseño del videojuego se centrará en la simplicidad y funcionalidad. Se desarrollarán los siguientes elementos principales:


Interfaz gráfica: Mostrará el tablero de 8x8, las piezas y botones básicos. Un menú previo a la partida permitirá al usuario elegir sus acciones.

Sistema de turnos: Controlará que los jugadores muevan solo cuando les corresponde.
Control de movimientos: Validará que cada pieza se mueva según las reglas. El usuario seleccionará la pieza, se mostrarán los movimientos posibles y luego seleccionará la casilla de destino.
Comunicación en red: Los movimientos realizados por un jugador se reflejarán en tiempo real en la pantalla del otro.
Estado del juego: El sistema detectará jaque, jaque mate o empate.
El diseño será modular y en 2D, permitiendo añadir funciones futuras.
Markdown: ![Texto alternativo]( https://thezugzwangblog.com/wp-content/uploads/2025/03/Colocacion-piezas-de-ajedrez-rey.webp)

## 3. Aportes
El principal aporte de este proyecto será la incorporación de nuevas reglas, piezas, movimientos y un nuevo modo de juego que no existen en el ajedrez tradicional. Por ejemplo, un peón evolucionado con un patrón de movimiento distinto.


También se creará un modo con reloj de tiempo que sumará tiempo al jugador al realizar un movimiento efectivo. Además, se integrará una ruleta que girará cada cierta cantidad de turnos, entregando cartas especiales ocultas al contrincante que tendrán probabilidad de ser efectivas.

Estas modificaciones buscarán darle un giro original al juego clásico, haciéndolo más dinámico y creativo. Las nuevas piezas tendrán funciones especiales y se evaluarán variantes en la forma de jugar, manteniendo el espíritu estratégico del ajedrez.
