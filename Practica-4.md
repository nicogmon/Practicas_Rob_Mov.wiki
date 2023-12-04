## Practica 4: global Navigation

Para abordar esta practica sobre navegación global hemos utilizado 2 recursos principales, un mapa de costes y navegación por VFF.

En primer lugar comenzamos con la creación del mapa de costes.  
Para esta tarea hemos seguido la siguiente estrategia:  
  1. Determinar el objetivo final de nuestro trayecto  
  2. Asignar costes en forma de onda de gradiente  con el centro en nuestro objetivo final, para este paso en cada nueva capa de esta onda se actualizara el peso o coste aumentando en 1 o 1.9 si el nodo se encuentra de forma diagonal de esta manera el coste es cada vez mayor según mas nos alejamos del objetivo.  
  3. Mientras se realiza la expansión guardamos los nodos que pertenecen a las paredes de los obstáculos  y asignamos a estos un coste muy grande
  4. Cuando hemos llegado a la posición del coche expandimos un poco mas para asegurarnos que el coche pueda encaminarse bien hacia el objetivo.  
  5. Una vez obtenido el gradiente debemos engordar las paredes, es decir aumentar el coste de los nodos cercanos a las paredes para generar lo que seria una rampa si viéramos los costes como alturas en un mundo 3D, con el objetivo de que el coche sea mas difícil que intente ir hacia esos nodos y de esta forma evitar chocar con las paredes.  
  6. Por ultimo definimos la parte interior de los objetos asignándole un coste igual que el de las paredes de forma que no pueda ocurrir que si el coche esta muy cerca elija ese nodo ya que el interior de las paredes tendría coste 0.  

En el código para una mejor representación normalizamos los valores del grid, para ello utilizo una copia del grid original quito el relleno de todos los obstáculos y normalizo todos los valores de forma que estén comprendidos ente 0 y 255 y se pueda ver de una forma mucho mas clara el gradiente.

Una vez conseguido el gradiente debemos navegar sobre el para alcanzar nuestro objetivo.  
  
Para ello utilizo la técnica VFF en este caso solo contando con el vector de atracción determinado por las posiciones del nodo de menor coste en el alcance del coche y la posición del coche.  

Para la obtención de estos nodos que nos guiaran durante el trayecto, seguimos la siguientes estrategia:  
  
Teniendo como base la posición del coche se exploran los nodos en el rango de un cuadrado hueco de 5x5, y se comparan quedándonos siempre con el menor, de esta forma determinamos el nodo que mas cerca estará del objetivo según nuestro gradiente, y podremos avanzar hacia el acercándonos así a nuestro objetivo final.  

Durante este proceso no tratamos de alcanzar el nodo que hemos elegido si no que comprobamos constantemente la posición del coche y si ese sigue siendo el nodo mas cercano, de forma que cuando el coche avanza el nodo cambie y siga avanzo en la dirección sin tener que preocuparse por si ha alcanzado el subjetivo propuesto al vff.  
  
Ademas esta técnica nos permite reaccionar en caso de que hubiera lago que nos desvara de nuestro camino permitiendo al coche recuperarse, al contrario de lo que pasaría si siguiéramos una ruta absoluta calculada previamente 