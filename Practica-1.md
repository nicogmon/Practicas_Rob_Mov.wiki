Practica 1
Para iniciar con este proyecto empiezo por probar los controles básicos del robot y como funciona su láser, para ello diseño un programa el cual avanza hasta detectar que tiene un obstáculo en frente a poca distancia.

Entendiendo ya como funciona el láser del robot añado al programa el uso del bumper para casos en los que el objeto no es de frente al robot.

Tras tratar el tema en clase empiezo una programación mas organizada en una maquina de estados de forma que el robot avance hasta detectar algo lo suficientemente cerca o chocar con el bumper, en ambos casos retrocede un poco y gira un angulo aleatorio para después seguir adelante. Con este método consigo un desplazamiento completamente aleatorio que no satisface muy correctamente la tarea a pesar de que con el tiempo acaba limpiando mayormente el espacio pero dejando muchos huecos.
Para tratar de cubrir mas espacio intento implementar una espiral inicial, tras la cual se vuelve al método anterior lo cual mejora algo el resultado pero sigue siendo ineficaz.

Cambio de estrategia e intento hacer barridos en S con el robot aunque la inexactitud del giro hace que no sea muy eficaz a falta de terminar de implementarlo entero.

Los giros de 90 grados se dificultan mucho con las herramientas disponibles en el robot y el movimiento en se es inexacto e ineficaz.
