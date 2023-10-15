Practica 2

Para comenzar con esta practica abordamos el problema del filtrado de la imagen buscando conseguir una imagen en la que filtrando por el color de la linea en este caso rojo dejando en la nueva imagen la linea en color blanco y el resto de la imagen obtenida en negro de forma que pudiéramos obtener información de la trayectoria en todo momento y sin ruido del resto de la imagen.

Gracias a esto obtenemos una imagen como la siguiente:

![Screenshot from 2023-10-13 23-25-52](https://github.com/nicogmon/Practicas_Rob_Mov/assets/102520722/fa8c8fb5-24bc-40f9-aa25-9718d4fb49d0)

Conseguido este punto debemos abordar el problema principal, el movimiento.
Para empezar con esta parte y familiarizarme con los controles de velocidad y los valores que pudieran tener estas realizo diferentes pruebas con ambas velocidades tanto lineal como angular.
una vez conocidos los valores que parecen controlables encontramos el problema de como controlar la velocidad angular necesaria que como se nos pide se soluciona con un controlador que nos dará el valor de velocidad angular en cuestión del error que tengamos.
Para calcular dicho error escogemos una linea de pixeles, la cual empezamos por escoger la linea central de la imagen, y contamos cuantos de ellos pertenecen a linea y guardamos la posición de estos en un array, gracias al contador de pixeles obtenemos la posición en mitad del array y con esto la posición de la mitad de la linea.
Nuestro error entonces sera la diferencia entre el centro de la imagen y el de la linea, tal que centro_imagen - centro_linea.  
Esto aparte del desplazamiento nos servirá para saber en que dirección girar.  
Para el calculo del PID empiezo por un controlador solo proporcional que con una velocidad lineal muy baja consigue un buen resultado pero en un tiempo muy alto. Al probar a subir al velocidad ya necesito implementar la parte derivativa del PID y la parte integral para que ayude a reducir las oscilaciones en tramos donde el error es muy leve.

Tras conseguir un PID que controlaba medianamente bien con una velocidad lineal constante de 4, procedo a intentar bajar el tiempo aumenta esta velocidad, aun subiendo la velocidad a 5 me doy cuenta que el tiempo sigue siendo muy alto y que con una velocidad de 6 los PID no son efectivos en las curvas y acaban oscilando mucho.  

Llegado a este punto intento implementar que el mismo controlador, rebaje también la velocidad lineal dependiendo del error pero el resultado obtenido no es nada bueno al llegar a las curvas y  el coche acaba chocando.  
Tras haber intentado esto y haber desistido por el mal funcionamiento decido controlar la velocidad identificando si el coche se encuentra o va a entrar en una curva dependiendo de un umbral de error máximo a partir del cual considero que el coche se encuentra en una curva o descontrolado y en el cual bajo manualmente la velocidad lineal a 4 y utilizo los valores de KP, KD y KI obtenidos en su momento.  
El identificar las curvas me permite subir la velocidad en las rectas o en curvas poco pronunciadas consiguiendo ya tiempos bastante mejores.
Aunque observo que detecta muy tarde el estado de curva y para solucionar esto obtengo un nuevo erro con el mismo procedimiento de antes pero habiendo subido mucho la linea de detección respecto a la imagen a pesar de que la primera linea de error ya la habia subido anteriormente para disminuir el tiempo de reacción ante las curvas.
Tras comprobar que de esta manera funciona de manera bastante eficiente se me ocurre la idea de probar a obtener el error de una linea próxima a esta nueva añadida y tras ajustar un poco la posición para no conseguir una reacción muy pronta y exagerada consigo obtener el error en un punto muy optimo y que me permite vueltas de 80-90 segundos con muy buena ejecución.

Con este último ajuste al probar en los diferentes circuitos me ocurre un error al perder la linea ya que si la curva es muy brusca la linea usada en la detección de curva falla obteniendo 0 pixeles habiendo perdido la linea y por tanto ocurría un error de indexacion al intentar acceder al array de pixeles.

Tras arreglar este problema con unas condiciones soluciono también la situación de perdida de la linea, omitiendo las lineas en las que se calcula el nuevo centro de la linea, de forma que el PID utiliza el centro hallado en la iteración anterior hasta encontrar la linea de forma que el giro se mantiene en la dirección mas cercana a la linea.  
Ademas a parte de ese sistema, en caso de que el coche empezara en una posición en la que no detecte la linea, o se chocara contra una pared el coche gira sobre si mismo buscando la linea, aunque esto, produce en ciertas situaciones un cambio en el sentido de la marcha por no poder saber la dirección en la que debe girar.

Ultimando detalles en los últimos días he probado a aumentar las velocidades sobretodo en rectas ya que en curvas es difícil poder utilizar una velocidad mayor que 5, aquí me encuentro el principal problema de que la diferencia entre la velocidad en recta y en curva es muy bruscas y en curvas largas como la del circuito simple en las que se consigue reducir muy bien el error va cambiando entre ambos estados muy frecuentemente y el coche avanza de forma irregular y con pequeñas oscilaciones.  

Finalmente teniendo en cuenta la ejecución de los 4 circuitos decido que la velocidad lineal adecuada para las rectas es de 7 para evitar estos cambios bruscos y oscilaciones y en curvas muy seguidas evitar perder el control por la alta velocidad de entrada.

En este primer vídeo vemos la ejecución con velocidad 7 en el circuito simple:


https://github.com/nicogmon/Practicas_Rob_Mov/assets/102520722/4069e394-c5bf-43ae-af31-5cdc46f1d7a4

Con esta velocidad consigo un  tiempo entre 70-80 segundos.  

En este otro vemos la ejecución con velocidad 8 en el circuito de Montreal donde se aprecia ya ese descontrol procedente de los cambios de velocidad:

https://github.com/nicogmon/Practicas_Rob_Mov/assets/102520722/c304696d-71db-43c4-bb35-bf6670b38f37


Como se ve, en curvas rápidas o no pronunciadas el coche no es capaz de realizar bien los giros, atribuyo esto a  los cambios entre velocidades de curve y de recta, haciendo que el coche se descontrole. A pesar de que por lo general vuelve a recuperar la linea y a controlarse, no me parece que sea una buena reacción y en un robot real seria inaceptable.
Ademas subiendo la velocidad de las rectas a 8 no consigo mejorar mucho los tiempos por vuelta exceptuando en circuitos con rectas muy largas o muchas rectas.


