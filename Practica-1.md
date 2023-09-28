Practica 1
Para iniciar con este proyecto empiezo por probar los controles básicos del robot y como funciona su láser, para ello diseño un programa el cual avanza hasta detectar que tiene un obstáculo en frente a poca distancia.

Entendiendo ya como funciona el láser del robot añado al programa el uso del bumper para casos en los que el objeto no es de frente al robot.

Tras tratar el tema en clase empiezo una programación mas organizada en una maquina de estados de forma que el robot avance hasta detectar algo lo suficientemente cerca o chocar con el bumper, en ambos casos retrocede un poco y gira un angulo aleatorio para después seguir adelante. Con este método consigo un desplazamiento completamente aleatorio que no satisface muy correctamente la tarea a pesar de que con el tiempo acaba limpiando mayormente el espacio pero dejando muchos huecos.
Para tratar de cubrir mas espacio intento implementar una espiral inicial, tras la cual se vuelve al método anterior lo cual mejora algo el resultado pero sigue siendo ineficaz.

Cambio de estrategia e intento hacer barridos en S con el robot aunque la inexactitud del giro hace que no sea muy eficaz a falta de terminar de implementarlo entero.

Los giros de 90 grados se dificultan mucho con las herramientas disponibles en el robot y el movimiento en se es inexacto e ineficaz.

Finalmente opto por una implementación aleatoria con espirales ya que los barridos en s no son eficaces por la cantidad de obstáculos del escenario y la poca información de la que dispone el robot.

Para la decisión de cuando debía realizar las espirales empiezo con un método aleatorio completamente siempre que estuviera en el estado forward sin tener ninguna condición mas. con el fin de mejorar la eficacia de las espirales paso a comprobar que el robot lleve un determinado tiempo avanzado el cual es aleatorio entre unos valores escogidos a base de muchas pruebas en las que pude medir el rendimiento de varios rangos de tiempos. Ademas antes de hacer la espiral el robot comprueba no tener un obstáculo a menos de un metro en frente suyo para poder evitar ciertas espirales que eran poco útiles ya que según empezar el robot detectaba un obstáculo y se veía obligado a parar.


Durante la implementación probé la idea de usar una variable que me permitiera saber el estado pasado para poder tomar mejores decisiones, como en el caso de la imagen en el que se establecía el estado anterior a forward si llevaba un determinado tiempo avanzando en ese estado de forma que al encontrar un obstáculo retrocediera y empezara una espiral ya que el tiempo avanzado hacia adelante indicaba que podía estar en una zona despejada.
![Screenshot from 2023-09-28 13-23-08](https://github.com/nicogmon/Practicas_Rob_Mov/assets/102520722/d7caf619-f849-4a37-9275-b79810cee3f6) 

Tras varias pruebas con este añadido no fui capaz de conseguir una eficacia real ya que dependía mucho del escenario y esta mejora no marcaba una mejor casi empeorando la ejecución del código al luchar contra la aleatoriedad 

En conclusión, para esta practica he optado por un método aleatorio con dirigido por una maquina de estados a la que he introducido algunos requisitos para crear un comportamiento que aunque aleatorio fuera capaz de tomar unas decisiones un poco mas ordenadas y eficaces que un código completamente aleatorio, llegando a conseguir puntuaciones de 80 con el tiempo suficiente.

A continuación adjunto vídeos del inicio de la ejecución y de otros momentos de esta ultima prueba en la que considero que el robot consigue el mejor resultado he podido obtener con este método.
![Screenshot from 2023-09-28 13-11-38](https://github.com/nicogmon/Practicas_Rob_Mov/assets/102520722/fa353fee-40d5-463e-aa38-00eb26ecf56b)


Video de los 3 primeros minutos:

https://github.com/nicogmon/Practicas_Rob_Mov/assets/102520722/0d107168-51a9-4155-bc85-73e3c2986ea2

Videos del resto de la prueba en las diferentes habitaciones o espacios: 

https://github.com/nicogmon/Practicas_Rob_Mov/assets/102520722/225219bb-5388-4526-b6a8-03feb963cc6a

https://github.com/nicogmon/Practicas_Rob_Mov/assets/102520722/0f050bbc-213d-42c2-bdd4-d70a16e4c825

[Screencast from 09-28-2023 12:57:21 PM.webm](https://github.com/nicogmon/Practicas_Rob_Mov/assets/102520722/7fb3d419-e89c-4e9c-aa5f-cf6ab746839c)




