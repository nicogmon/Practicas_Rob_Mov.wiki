Practica 2

Para comenzar con esta practica abordamos el problema del filtrado de la imagen buscando conseguir una imagen en la que filtrando por el color de la linea en este caso rojo dejando en la nueva imagen la linea en color blanco y el resto de la imagen obtenida en negro de forma que pudiéramos obtener información de la trayectoria en todo momento y sin ruido del resto de la imagen.

Gracias a esto obtenemos una imagen como la siguiente:

![Screenshot from 2023-10-13 23-25-52](https://github.com/nicogmon/Practicas_Rob_Mov/assets/102520722/fa8c8fb5-24bc-40f9-aa25-9718d4fb49d0)

Conseguido este punto debemos abordar el problema principal, el movimiento.
Para empezar con esta parte y familiarizarme con los controles de velocidad y los valores que pudieran tener estas realizo diferentes pruebas con ambas velocidades tanto lineal como angular.
una vez conocidos los valores que parecen controlables encontramos el problema de como controlar la velocidad angular necesaria que como se nos pide se soluciona con un controlador que nos dará el valor de velocidad angular en cuestión del error que tengamos.
Para calcular dicho error escogemos una linea de pixeles y contamos cuantos de ellos pertenecen a linea y guardamos la posición de estos en un array, gracias al contador de pixeles obtenemos la posición en mitad del array y con esto la posición de la mitad de la linea.
Nuestro error entonces sera este centro menos el centro de la imagen.\n 
Para el calculo del PID empiezo por un controlador solo proporcional que con una velocidad lineal muy baja consigue un buen resultado pero en un tiempo muy alto. Al probar a subir al velocidad ya necesito implementar la parte derivativa del PID y la parte integral para que ayude a reducir las oscilaciones en tramos donde el error es muy leve.



