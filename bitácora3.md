En la primera parte de esta clase, (antes de coffe organizado organizado por un compañero y yo), se inició con la noticia de la semana presentada por un equipo de compañerxs, en la cual se muestra como un robot cuyo objetivo es realizar cirugías, logra realizar un ejercicio de practica para las mismas eficazmente en un tiempo menor a un cirujano experimentado. La noticia da paso a una serie de preguntas y repuestas éticas, legales, morales y de apreciación personal sobre las implicaciones de una posible falla en el procedimiento de la misma causando un accidente.


Como ya mencioné antes fue mi turno de realizar el coffee y fue todo un éxito, mientras este se realizaba no paraba de escuchar lo rico que estaban los queques que llevé lo cual fue muy lindo. Como concepto el coffee se me hace genial, genera una interacción y sentimiento de pertenencia gigante, no solo con compañerxs, sino que también con el cuerpo docente.


Los conceptos vistos en clases son exactamente los mismos de la clase pasada (bitácora2), por lo que creo que volver a ponerlos en esta sería solo rellenar, la única diferencia fue un énfasis en el publisher y subscriber pues es en estos se enfocaría el desafío.
Como feedback, se agradece el conocimiento y disposición de todo el cuerpo docente en la parte práctica de la clase pues ayudan y de muy buena forma, y en la parte teórica no sé si sea el enfoque o que, sumado a que no estoy acostumbrado a no utilizar la interfaz gráfica, es complicado llegar a entender lo que está pasando, no obstante, hoy lo logré mientras estaba sentado en el computador, como dicen, otra cosa es con guitarra.



el desafío, textualmente, era:

Crear un nodo de ROS que se suscriba al tópico donde
publica el Joystick del Duckiebot y publique en el tópico de
las ruedas.
Si es presionado
 el botón “B”, todos los movimientos en los
ejes deben anularse (= 0).

desafío que logramos en un 90% a mi entender pues realizamos todo lo pedido siendo funcional, pero en el mapeo no logramos ajustar los rangos de buena manera, quedando un manejo del duckiebot un tanto complicado, estuvimos los últimos 20 minutos de la sesión tratando de ajustar los mismos y nos quedamos sin tiempo, sin mencionar que varias veces tuvimos que reiniciar todo el proceso pues la terminal se quedaba pegada y no podíamos avanzar sin reiniciarla donde claramente no se guardaba nuestro progreso. No obstante estamos a unas pocas líneas de código de que quede óptimo.

adjunto el código realizado 
PD, si no está el código es por un simple razón, mi compañero de equipo no lo manda aún, apenas lo haga edito la bitácora

[código](https://github.com/maxfloresv/duckietown/blob/main/src/test.py)