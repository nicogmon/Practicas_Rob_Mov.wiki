## Practica 4: global Navigation

Para abordar esta practica sobre navegación global hemos utilizado 2 recursos principales, un mapa de costes y navegación por VFF.

En primer lugar comenzamos con la creación del mapa de costes.  
Para esta tarea hemos seguido la siguiente estrategia:  
  1. Determinar el objetivo final de nuestro trayecto  
  2. Asignar costes en forma de onda de gradiente  con el centro en nuestro objetivo final, para este paso en cada nueva capa de esta onda se actualizara el peso o coste aumentando en 1 o 1.9 si el nodo se encuentra de forma diagonal de esta manera el coste es cada vez mayor según mas nos alejamos del objetivo.  
  3. Cuando hemos llegado a la posición del coche expandimos un poco mas para asegurarnos que el coche pueda encaminarse bien hacia el objetivo.  
  4. Una vez obtenido el gradiente debemos engordar las paredes, es decir aumentar el coste de los nodos cercanos a las paredes para generar lo que seria una rampa si viéramos los costes como alturas en un mundo 3D, con el objetivo de que el coche sea mas difícil que intente ir hacia esos nodos y de esta forma evitar chocar con las paredes. 