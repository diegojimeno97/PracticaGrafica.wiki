# ¿Qué hemos hecho?
El proyecto consta de dos partes bien diferenciadas, la primera de modelado en Blender y la segunda de creación de entorno y programación del motor de juego en Maratis.
El juego consiste en un escenario de ambientación medieval/renacentista, donde el usuario que controla al personaje en primera persona, puede caminar libremente por él.
La zona es un pequeño poblado dentro de una muralla, y con un pequeño bosque exterior.

# ¿Cómo se hizo?
Como hemos comentado, el proyecto tiene dos partes, que serán descritas a continuación:
## Blender
Al comienzo del proyecto, la intención era crear nuestros propios modelos e introducirlos en el motor de Maratis, pero tras un periodo de aprendizaje de Blender, y darnos cuenta lo costoso que era, descubrimos que no era viable hacer la totalidad de los modelos desde el inicio.
Los modelos 3D, fueron seleccionados de Internet, de páginas que suministraban modelos con licencias de uso libre.
El uso de modelos externos no fue fácil debido a las exigencias de Maratis, y hubo que hacer una gran variedad de tareas:
1. Comprobar que el modelo esté correcto.
2. Añadir texturas a modelos que no tuviesen y corregir las defectuosas.
3. Corregir problemas de texturas derivados del uso en Maratis, algo que llevó mucho tiempo y esfuerzo debido a lo restrictivo que es Maratis en este sentido. Las texturas deben tener ciertas propiedades de cierta forma, y las capas estar en el orden estricto que obliga Maratis.
4. Ajustar los tamaños de los modelos para que estén en la misma escala relativa.

El entorno(suelo, cielo, y limitaciones como el acantilado) fué hecho completamente desde 0 en blender, con sus correspondientes texturas. 

## Maratis
El motor de juego Maratis y sus peculiaridades, nos dieron los problemas con las texturas mencionados anteriormente, que hacían que los modelos se viesen completamente opacos, oscuros, y que reflejaban la luz.
Tras solucionarlos, pudimos centrarnos en el modelado, los tamaños y la programación en Maratis mediante el lenguaje de programación Lua.
Creamos las siguientes características:
- Agrupación de todos los modelos creando el escenario:
- Jugador:
- Movimiento del jugador:
- Ciclo día y noche:
- Sonidos:

### La eterna lucha con las texturas
Hemos decidido usar [GIMP](https://portableapps.com/apps/graphics_pictures/gimp_portable) junto con la extensión [Insane Bump (1.0.6)](http://registry.gimp.org/node/28638) (Filters>Map>InsaneBump...) para realizar las diferentes texturas y conseguir un objeto lo mas detallado posible. Las capas que exporta dicho programa son:
1. **Difusse (d):** Es la capa encargada de detallar el color principal del objeto
2. **Specular (s):** Determina el brillo o la oscuridad del objeto en los diferentes puntos de la textura. (Una piedra y un cristal, poseen diferentes niveles de reflejo, no tiene que ver con la forma en sí, si no con el material usado)
3. **Normal (n-mn-sn-ln-hn [Preferido: n]):** Muestra toda la geometría del objeto, adaptandolo a la textura adecuada (Una textura de una ventana sobre un plano no tiene el mismo grosor en el marco que en el propio cristal).
4. **Emit/Occlusion (a):** Es la luz que emite el objeto en todas sus áreas. (Si el objeto posee una esquina, la esquina no emite la luz con la misma intensidad en todo el objeto).
5. **Displacement (h):** No usaremos esta capa.

**LAS CAPAS DEBEN DE ESTAR EN EL MISMO ORDEN EXPUESTO PARA EVITAR INCOMPATIBILIDADES BLENDER/MARATIS**

# Explicación del movimiento en maratis (Diagrama)
![Diagrama UML](https://i.imgur.com/awybKIK.png)

*Sigue, hace referencia literal al verbo, puesto que la acción de este objeto es la de perseguir a otro objeto.
*Mira a, horienta el objeto a otro objeto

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

# Realización del trabajo
El trabajo está formado por los diferentes mallas que se diseñarán en Blender y posteriormente se animarán en Maratis.

## Blender: [Mallas](https://github.com/diegojimeno97/PracticaGrafica/projects/2)
Cada malla posee una descripción que permitirá identificar las tareas que se realizarán. En la pestaña proyectos **SOLO** se harán las propuestas que deberán de seguir los diferentes mallas. Las mallas están colocadas de izquierda a derecha dependiendo de la urgencia a la que atiende dicha malla. Algunos objetos son opcionales o tienen extras, dichos extras están ordenados por nivel de preferencia.

Para mostrar una imagen deberás de escribir \!\[Nombre de la foto\](http://sitio/urlimagen.jpg). 
Si lo que deseas es poner un enlace será \[Texto del enlace\](http://sitio/url).

Puedes usar [imgurl](https://imgur.com/) (no se necesita cuenta) para publicar una imagen, o subirla en un servidor cualquiera.

En el caso de encontrase con algún problema o bloqueo (a la hora de diseñar), se creará un error y se asociará con el proyecto escrito.

## Maratis: [Animación](https://github.com/diegojimeno97/PracticaGrafica/projects/3)
Las animaciones funcionan de la misma forma que las mallas

# Programas Utilizados
- Manatis 3D: http://www.maratis3d.org/?page_id=57
- Blender: https://www.blender.org/download/
- Add-ons para Blender: https://goo.gl/zSfFLR
- GIMP: https://portableapps.com/apps/graphics_pictures/gimp_portable
- Insane Bump: http://registry.gimp.org/node/28638
  
