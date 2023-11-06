Practica 3: Obstacle avoidance

Para abordar esta practica nos proponen utilizar navegación local con VFF (Virtual Force Field), basado en usar fuerzas de atracción y repulsión para controlar el movimiento del formula 1.  
  
Para la fuerza de atracción usaremos la diferencia de coordenadas entre las coordenadas de los waypoint(puntos que se deben alcanzar dentro del circuito ya predefinidos), y la coordenadas del coche, obteniendo así un vector local con dirección y magnitud hacia el waypoint que tratamos de alcanzar. De este vector de atracción utilizaremos la componente x para calcular la velocidad lineal y la componente y para el calculo de la velocidad angular.  
En el caso de esta fuerza, en primer lugar decido limitar ambas componentes para que como máximo pudieran valer 5 y 3 en la componentes x e y correspondientemente. Así en caso de que la fuerza de atracción fuera muy grande, por la distancia o angulo hacia el waypoint, no se obtuviera una fuerza demasiado grande que se convertiría en una velocidad excesiva y descontrolada. Ademas de esta limitación después ambas componentes se multiplicaran por factores menores a 1 que permiten igualar las fuerzas de atracción y de repulsión, que veremos ahora como se ha realizado su calculo.  

Para la fuerza de repulsión utilizamos el láser integrado en el formula 1, de forma que obtendremos todos los datos y después utilizaremos las funciones parse_laser_data y laser_vector para interpretar y convertir a un vector suma de todos los obstáculos detectados. al empezar a usar esta función nos damos cuenta que según estaba definida en la practica 1 la magnitud del vector era directamente proporcional a la distancia por tanto si los objetos estaban cerca la fuerza de repulsión seria mayor que si estaos esta cerca. Para arreglar esto en mi caso decido sustituir la d que se encontraban multiplicando al coseno o seno del angulo por una exponencial de -d de forma que si la distancia aumenta la fuerza disminuye y ademas lo tenemos limitado a que como máximo valga uno, no tendiendo a infinito si la distancia es muy pequeña.
![image](https://github.com/nicogmon/Practicas_Rob_Mov/assets/102520722/2eceea59-3697-4a7c-90a7-cc67fec6e04f)  

En este otro caso los factores de ajuste son bstante grandes ya que los valores estan concentrados entre uno y cero siendo dificil que alcancen siquiera el 1 por tanto usamos valores bastante mayores que en la atraccion para poder igualar ambas fuerzas.

Para obtener una fuerza resultante que nos sirva para manejar la velocidad lineal y angular sumamos ambas fuerzas y en mi caso en la componente x de la fuerza media le sumo 1 para intentar que siempre tenga como mínimo velocidad lineal de 1 así en caso de bloqueo por fuerzas iguales pueda seguir avanzando y no quedarse bloqueado.

Con este calculo de fuerzas conseguimos obtener una imagen simulada de las fuerzas que ira cambiando al encontrarse los diferentes objetos:  

[Screencast from 11-05-2023 11:53:56 AM.webm](https://github.com/nicogmon/Practicas_Rob_Mov/assets/102520722/958264e1-278a-4bb5-bdca-e74131293ec7)  


En donde se observa la fuerza atractiva en verde la repulsiva en rojo y la resultante en negro.

Durante la ejecución del programa me he encontrado con diferentes problemas, como podrían ser puntos muy lejanos que descontrolaban la ejecución a pesar de la limitación, puntos muy cercanos a obstáculos, que impedían que el coche se acercara lo suficiente para considerarlos como alcanzados, o reacciones muy tardías por un exceso de velocidad buscando una ejecución un poco mas rápida de la vuelta.

Para solucionarlos he implementado diferentes medidas como han sido que si la distancia al punto fuera mayor que 30 metros la fuerza de atracción seria 5 en su componente x siendo esta la máxima limitada después y la su componente y valdría 0 ya que considero que el objetivo se encuentra demasiado lejos como para poder asegurar que no haya una pared de por medio en la dirección en la que se encuentra el objetivo.  

Para nuestro segundo problema aumento la distancia de alcance a 2 metros de forma que pase lo suficientemente cerca de los puntos como para que se considere que los ha alcanzado pero evitando tener que alcanzar tanta precisión que obligaba al coche a ir muy despacio cuando se acercaba al punto debida la poca fuerza de atracción. Por tanto priorizo el que el coche consiga ir de manera fluida y navegando sin chocar con ningún obstáculo y sin detenerse mucho ni generar cambios tan bruscos de velocidades, a pesar de que podría bajar la velocidad distancia de detección un poco mas pero con una peor ejecución.

Para el ultimo problema que habíamos detectado en el que el coche reaccionaba tarde o lento a un objeto normalmente que se encontraba justo de frente a el considero que si la componerte x de la fuerza de repulsión es mayor a 0.9 el obstáculo esta muy cerca y reduzco la componente x de la fuerza resultante, y por tanto su velocidad lineal, a la mitad para permitir que el coche pueda esquivarlo sin chocar.

Por último añado otra pequeña medida para que en caso de que la fuerza lineal total que obtenemos sea muy baja normalmente por casos como el anterior en el que nos encontramos un obstáculo en la misma dirección que nuestro objetivo obligo al coche a seguir avanzando aumentando su componente x en 1 y multiplicando la componente y de repulsión por 2 para favorecer que avance lento y esquive el obstáculo.

Para finalizar dejo un vídeo de la ejecución del coche:

https://github.com/nicogmon/Practicas_Rob_Mov/assets/102520722/78f0052a-4e97-489e-877f-df0d398d8eef






