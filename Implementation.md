# ¿Qué hemos hecho?
El proyecto consta de dos partes bien diferenciadas, la primera de modelado en Blender y la segunda de creación de entorno y programación del motor de juego en Maratis.
El juego consiste en un escenario de ambientación medieval/renacentista, donde el usuario controla al personaje en primera persona que puede caminar libremente.
La escena es un pequeño poblado dentro de una muralla, y con un pequeño bosque.

# ¿Cómo se hizo?
## Blender
Al incio del proyecto, la intención era crear nuestros propios modelos e introducirlos en el motor de Maratis, pero tras un periodo de aprendizaje de Blender, y darnos cuenta lo costoso que era, descubrimos que no era viable hacer la totalidad de los modelos desde el inicio.
Los modelos 3D, fueron seleccionados de Internet, de páginas que suministraban modelos con licencias de uso libre.
El uso de modelos externos no fue fácil debido a las exigencias de Maratis, y hubo que hacer una gran variedad de tareas:
1. Comprobar que el modelo esté adaptado y programado para Blender, en caso contrario importarlo adecuadamente.
2. Añadir texturas a aquellos modelos que no tuviesen y corregir las defectos tanto de modelado, cómo de texturas.
3. Corregir problemas de texturas derivados del uso en Maratis, algo que llevó mucho tiempo y esfuerzo debido a lo restrictivo que es Maratis en este sentido. Los materiales deben tener ajustados correctamente un conjuto propiedades (de manera muy restringida) y las capas estar en el orden estricto que obliga Maratis.
4. Ajustar los tamaños de los modelos para que estén en la misma escala relativa.

El entorno (suelo, cielo, y limitaciones de áreas) fué hecho completamente desde el inicio en blender, con sus correspondientes texturas. 

## Maratis
El motor de juego Maratis y sus peculiaridades, nos dieron los problemas con las texturas mencionadas anteriormente, que hacían que los modelos se viesen completamente opacos, oscuros, y que reflejaran la luz. Alguna de las restricciones más importantes con las mallas creadas en Blender se encuentran disponibles [aqui](http://www.maratis3d.org/?p=277).

Algunas de las tareas más relevantes fueron:
### Exportación de los diferentes modelos a Maratis
Los modelos fueron importados a Maratis y adaptados, puesto que al tener todos ellos texturas debían de tener las rutas relativas adecuadas para la representación de los materiales. Para importar las mallas se debe de añadir a maps todas las texturas (se han organizado por carpetas) y a mesh todas las mallas.

#### Orden y compatibilidad de las capas
Las capas deben de estar en este orden para una correcta exportación de los modelos:
1. **Difusse (d):** Es la capa encargada de detallar el color principal del objeto
2. **Specular:** Determina el brillo o la oscuridad del objeto en los diferentes puntos de la textura. (Una piedra y un cristal, poseen diferentes niveles de reflejo, no tiene que ver con la forma en sí, si no con el material usado)
3. **Normal:** Muestra toda la geometría del objeto, adaptandolo a la textura adecuada (Una textura de una ventana sobre un plano no tiene el mismo grosor en el marco que en el propio cristal).
4. **Emit/Occlusion (a):** Es la luz que emite el objeto en todas sus áreas. (Si el objeto posee una esquina, la esquina no emite la luz con la misma intensidad en todo el objeto).
5. **Displacement (h):** No usaremos esta capa.

**LAS CAPAS DEBEN DE ESTAR EN EL MISMO ORDEN EXPUESTO PARA EVITAR INCOMPATIBILIDADES BLENDER/MARATIS**

### Agrupación de todos los modelos creando el escenario


### Jugador
Una vez solventados todos los problemas de modelado y texturización, se intentó realizar un personaje articulado que se desplazara por el entorno, se comprobó la dificultad, no solo de modelar los huesos, unirlos al propio modelo y que este realizara movimientos, si no que en conjunto se viera natural para el jugador y adaptado a su propio entorno (movimiento de ropa). Resultó imposible de realizar movimientos tan complejos y se desechó la idea de mostrar un personaje principal.

### Movimiento del jugador
Para realizar el movimiento en realidad lo que se desplaza es el objeto "Jugador", ese objeto, por herecia, desplaza a la cabeza y a su vez, por herencia, desplaza la cámara. Cuando se rota se gira en el eje de las Y (horizonte) se rota todo el cuerpo. Sin embargo cuando se rota sobre el eje de las X (tangente del horizonte) se desplaza la cabeza y con ella la cámara.

![Diagrama UML](https://i.imgur.com/0ABOLZq.png)

### Limitaciones en el mapa
Alrededor del mapa se ha bloqueado el acceso a los lugares que se consideran lejanos para mostrar cierta distancia con el fondo. Son bloques en los que si se entra en contacto con ellos el editor da un efecto de niebla y cuando se aleja desaparece. La niebla en realidad es un efecto de la cámara, que hace que se vea el entorno de diferente forma, según el tiempo en el que se esté en contacto con el bloque aumentará más la niebla hasta alcanzar un cierto límite (se sigue una proporción lineal)

### Ciclo día y noche
Se ha hecho un procedimiento para realizar todas las transiciones entre el día y la noche. En dicho procedimiento se pasa por parámetro el rgb actual, la suma que se quiere alcanzar de rgb y la hora desde la que se empieza. El procedimiento se encargará de devolver un array de valores que se utilizará para dar la luz deseada al foco.

### Sonidos
Los sonidos se ejecutan de cada minuto, de forma alternada. Cada sonido está almacenado en formato en la carpeta sounds. Dependiendo del ciclo de dia o de noche se cambiará el sonido (se hace a la hora de detallar si es de día o de noche)

# Fuentes de información utilizadas
Aquí se describen los estándares a seguir en el proyecto. Además se incluyen algunos enlaces utilizados para realizar dicho proyecto (videotutoriales, wikis,...).
Para guiarnos en esta tarea utilizaremos diferentes tutoriales/wikis:
## Wiki (Soporte oficial)
- [Wiki LUA-Maratis](http://wiki.maratis3d.org/index.php?title=Lua_scripting)
- [Wiki Maratis](http://wiki.maratis3d.org/index.php?title=Main_Page)
- [Documentación de Blender](https://docs.blender.org/manual/en/dev/)
- [Compatibilidad Blender Vs Maratis](http://www.maratis3d.org/?p=277)

## Foros
- [Foro oficial Maratis](http://forum.maratis3d.org)
- [Blender](https://www.blender.org/forum/)
- [Proyecto Fin de carrera UVa](http://uvadoc.uva.es/handle/10324/2951)

## Videos
- [Tutorial de LUA](https://www.youtube.com/watch?v=iMacxZQMPXs)
- [El secreto del realismo son las texturas](https://www.youtube.com/watch?v=W07H7xeUnGE)
- [Textura de telas en Blender](https://www.youtube.com/watch?v=zcFZ8gsljNs)

## Libros
- [Fundamentos de Síntesis de Imagen 3D: Un Enfoque práctico a Blender](http://www.esi.uclm.es/www/cglez/fundamentos3D/)
- [Blender y Yafray: Aprende en 24h Blender y Yafray. Diseño Gráfico 3D con Software Libre](http://www.esi.uclm.es/www/cglez/downloads/blender/24hBlenderYafray.pdf)

## Lista de atajos Blender
![Lista de atajos Blender](https://blender3drecursos.files.wordpress.com/2015/07/blender3d-shortcuts-infographic.png)

# Recursos
Algunos recursos importantes para la realización de las diferentes mallas
## Texturas
- [textures.com](https://www.textures.com/)
- [textureking.com](https://www.textureking.com/)

# Programas Utilizados
- Manatis 3D: http://www.maratis3d.org/?page_id=57
- Blender: https://www.blender.org/download/
- Add-ons para Blender: https://goo.gl/zSfFLR
- GIMP: https://portableapps.com/apps/graphics_pictures/gimp_portable