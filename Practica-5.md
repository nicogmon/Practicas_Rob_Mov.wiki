## Practica 5: MonteCarlo laser-based robot localization

Para el desarrollo de esta práctica, nos hemos centrado principalmente en la implementación del algoritmo de Monte Carlo para la localización, utilizando el sensor láser del robot y métodos probabilísticos. Este algoritmo se basa en el concepto de mantener un conjunto de partículas (hipótesis) que representan posibles ubicaciones del robot en el entorno. A medida que el robot se mueve y recopila datos sensoriales, las partículas se actualizan y se les asigna una probabilidad basada en cuán bien coinciden con las observaciones reales. Con este enfoque probabilístico, las partículas que se alinean mejor con las lecturas del sensor tienen más peso, lo que aumenta la probabilidad de que se agrupen alrededor de la verdadera posición del robot. De esta manera, el algoritmo nos proporciona una estimación precisa de la ubicación del robot en un mapa.

![image](https://github.com/nicogmon/Practicas_Rob_Mov/assets/102520722/0a65306c-aa1c-4dc1-b147-e345d331573a)

### Desarrollo y complicaciones del algoritmo  

Para el diseño de este algoritmo hemos seguido los siguientes pasos:

1. Creacion de N particulas de forma aleatoria en el mapa evitando partículas fuera de nuestros limites de 400x400  
2. Generar movimiento del robot y de las partículas a su misma vez y siguiendo el mismo movimiento aunque añadiendo una pequeña dispersión que evita la superposición de partículas y una mejor re localización.  
3. Creación de láseres virtuales y comparación con láser del robot(referencia) para calcular los pesos correspondientes de cada partícula  
4. Desaparición de partículas de menor peso sustituidas por partículas parecidas a aquellas de mayor peso generadas gracias a un error aleatorio sumado a la posición de las partículas de mayor peso.

Gracias a este algoritmo las partículas van agrupándose en zonas con mayor probabilidad de ser la posición real del robot acabando todas ellas alderredor una zona que debería ser cercana a la posición del robot.

Durante el desarrollo de la practica me he dado cuenta de que la localización prontia del robot puede depender mucho de la primera generación de partículas sobretodo debido a la orientación que estas adquieran ya que una partícula cercana al robot pero con orientación completamente opuesta adquirirá muy poco peso y en cambio una lejana pero que observe unas medidas semejantes puede adquirir mayor peso.  
He detectado que en este problema también influye mucho el hecho de no haber implementado mayor movimiento del robot que una navegación en círculos constantes, aun asi a pesar de que en algunas pruebas las partículas se amontonen en una posición no muy prometedora si se deja el suficiente tiempo las partículas se van desplazando y encontrando una posición mejor.  
Para intentar evitar este caso he aumentado el numero de partículas lo máximo posible que permitiera al programa funcionar de manera correcta sin fallos por un tiempo de computación muy alto.  
Para intentar reducir tiempos de computo, hemos utilizado varias herramientas:  
En primer lugar se nos dio un mapa reducido que disminuía el tiempo de computo de la generación de láseres virtuales. Por otra parte para reducir también  este tiempo en nuestro láseres virtuales solo simulamos un numero X de rayos distribuidos en los 180 rayos de láser que suele tener nuestro robot. A pesar de esto, dado el elevado numero de partículas y por tanto numero de láseres que simular el coste computacional seguía siendo muy alto e impedía el buen funcionamiento de la localización.  
Dada esta situación y para poder aumentar la cantidad de partículas usamos la biblioteca de multiprocessing de python que permite simular el uso de thread a través de paralelismo.  
En mi caso he usado esta herramienta solo para el computo, para evitar el paso de múltiples argumentos a los procesos que dificultaba mas su uso y solo con esto conseguí ya un buen funcionamiento de la localización. Mas tarde intente utilizar de nuevo esta herramienta para la comparación de los láseres pero el coste de crear estos "hilos" era mayor que el coste de comparar dichos láseres y ralentizaba el funcionamiento de la practica.

https://github.com/nicogmon/Practicas_Rob_Mov/assets/102520722/2af5784f-fbd9-45dc-ba8d-bba2984f59ab  

En este primer vídeo observamos el caso ideal en el que una partícula se genera cercana y bien orientada y por tanto el tiempo de localización es bastante bajo.

https://github.com/nicogmon/Practicas_Rob_Mov/assets/102520722/5a7ce3d7-b5fc-43ef-8fdc-fe45d4ba3685  

https://github.com/nicogmon/Practicas_Rob_Mov/assets/102520722/d9ae6c1c-6a4a-46cd-a986-fe9280238f2b


En estos vídeos la partículas ya no están en posiciones tan ideales y por tanto tarda mas en localizarse pero poco a poco se van re localizando y llegando al objetivo 


https://github.com/nicogmon/Practicas_Rob_Mov/assets/102520722/02464d41-46f6-4161-a735-c70281d60d0f


En este ultimo vídeo vemos el peor de los caso que por alguna simetría de la casa y cierto colocación de las partículas, ubica inicialmente muy mal las partículas y debido al alto coste el robot tampoco mantiene su movimiento pero nos sirve para ver como realmente si el movimiento del robot hubiera cambiado podría localizarse bien y aun así en este ejemplo acaba localizándose pasada un tiempo considerable.
Ademas he notado que influye el estrés al que este sometido el procesador ya que para conseguir este caso he realizado varias pruebas muy seguidas de forma que el procesador estuviera muy estresado.