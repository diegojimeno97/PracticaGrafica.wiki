# Ejecución del programa
Está disponible en [este enlace](https://github.com/diegojimeno97/PracticaGrafica/releases) cada una de las diferentes versiones disponibles del juego (GNU/Linux, Windows, macOS). Para ejecutar el juego depende de la version del sistema que estés usando:
* setup.cmd: Se deberá hacer un doble click
* setup.sh: Ejecutar desde el terminal el fichero

Este programa es portable, lo que significa que no modifica ni altera **ningún** registro y **no** requiere instalación/desinstalación puesto que los ficheros que se descargan son simplemente ejecutados.

**Nota:** Si en la ventana de comandos aparece alguna advertencia (TiXmlDocument load failed), se trata de un error al cargar los objetos y texturas puesto que el interprete está intentando buscar los modelos sin estos haberse descomprimido y almacenado en la memoria.

# Instrucciones del juego
Algunos de los comandos más importantes que realiza el juego

<kbd>Esc</kbd>: Salir del juego

<kbd>w</kbd>: Ir hacia adelante

<kbd>s</kbd>: Ir hacia atrás  

<kbd>a</kbd>: Ir hacia la izquierda

<kbd>d</kbd>: Ir hacia la derecha

<kbd>Ratón</kbd>: Girar hacia cualquier dirección

<kbd>Click izquierdo</kbd>: El jugador se desplaza más rápido, pudiendo ascender por las escaleras

# Funcionamiento del juego
El juego muestra el avance del día y noche actual en el cual:
* Empieza a amanecer a las 9 hasta las 10 de la mañana
* El sol se pone desde las 21 hasta las 22 de la noche

Además cada cierto tiempo emite sonidos diferentes dependiendo de si es de día o de noche.