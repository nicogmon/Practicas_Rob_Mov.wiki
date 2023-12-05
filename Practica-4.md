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

Aquí un ejemplo de grid donde se ve el objetivo en negro y partiendo de ahí el gradiente de color hasta llegar a blanco indicando el aumento de distancia hasta el objetivo y por tanto coste mayor.

![Screenshot from 2023-12-05 15-30-59](https://github.com/nicogmon/Practicas_Rob_Mov/assets/102520722/0d94805c-3dd8-4330-8c40-1fe088bc99c6)



Una vez conseguido el gradiente debemos navegar sobre el para alcanzar nuestro objetivo.  
  
Para ello utilizo la técnica VFF en este caso solo contando con el vector de atracción determinado por las posiciones del nodo de menor coste en el alcance del coche y la posición del coche.  

Para la obtención de estos nodos que nos guiaran durante el trayecto, seguimos la siguientes estrategia:  
  
Teniendo como base la posición del coche se exploran los nodos en el rango de un cuadrado hueco de 5x5, y se comparan quedándonos siempre con el menor, de esta forma determinamos el nodo que mas cerca estará del objetivo según nuestro gradiente, y podremos avanzar hacia el acercándonos así a nuestro objetivo final.  

Durante este proceso no tratamos de alcanzar el nodo que hemos elegido si no que comprobamos constantemente la posición del coche y si ese sigue siendo el nodo mas cercano, de forma que cuando el coche avanza el nodo cambie y siga avanzo en la dirección sin tener que preocuparse por si ha alcanzado el subjetivo propuesto al vff.  
  
Ademas esta técnica nos permite reaccionar en caso de que hubiera lago que nos desvara de nuestro camino permitiendo al coche recuperarse, al contrario de lo que pasaría si siguiéramos una ruta absoluta calculada previamente 

En la fase de navegación he ido probando distintas estrategias variando el rango de detección o las velocidades, al empezar y tal y como habíamos hecho en la anterior practica y como es típico al usar una navegación basado en vff intente asignar pesos a la fuerza en x y en y para asi limitar las oscilaciones limitando disminuyendo el valor que le pasaba como velocidad de giro.  
  
Por ora parte, al ver que este método no era nada efectivo decidí directamente limitar a partir de ciertos valores, así podría evitar fuerzas y velocidades muy grandes, esta solución parecía ser satisfactoria pero aun generaba muchas oscilaciones porque perdía un poco de reactividad, al no dejar que el coche actuara de la manera que requería esta navegación tan reactiva e instantánea por tanto finalmente decido deslimitar la velocidad, a pesar de que en alguno giros llega a pasar cerca de algunas esquinas pero no llegando a chocar gracias al engorde de las paredes.   

En el primer vídeo podemos ver todo el proceso aunque evito mostrar muchas veces el grid para que el proceso dure considerablemente menos,
he realizado 4 vídeos con distintos objetivos en partes muy diferentes del mapa y que le obligan a coger diferentes rutas y tipos de curvas mas cerradas y o mas graduales viendo que el coche responde de manera correcta ante cualquier estimulo.  
En el resto de vídeos se omite el proceso de engordado de paredes para evitar tiempos muy largos.


[recorrido_1.webm](https://github.com/nicogmon/Practicas_Rob_Mov/assets/102520722/26e7e894-7daf-4b0c-af20-bbd6a745bc9f)




https://github.com/nicogmon/Practicas_Rob_Mov/assets/102520722/e31e0c52-3ddb-4bf2-b280-b47f562a36c1



[recorrido3.webm](https://github.com/nicogmon/Practicas_Rob_Mov/assets/102520722/d4517a17-e362-4f5e-99a2-60dfb4ebb0d9)


https://github.com/nicogmon/Practicas_Rob_Mov/assets/102520722/8b123a24-a357-4157-947d-18aac9f2d9e9


