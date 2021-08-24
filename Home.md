Welcome to the Actividad-1.4-threads wiki!

Mediante el código de integral definida por método del trapecio (paralelizado) se analiza el número de threads óptimo para su solución usando 1x10^8 puntos en el intervalo de [0,1] de la función 4/(1+x^2)

El programa se realizó en C

Usando la librería <omp.h>


Con un número de pasos = 100000000 para tener un resultado más exacto de la integral ecaluada por el metodo de trapecios.


En la ejecución del programa se imprime el resulado de evaluar la integral y tambien el número de Threads y el tiempo que tomó.

![Ejemplo de Ejecución](https://github.com/Adrianalb/Actividad-1.4-threads/blob/main/Ejecuciones.JPG)


Se realizo una gráfica mostrando la forma en que cada uno de los threads solicitados atiende el llamado de servicio. 

Se obtuvo la siguiente tabla registrando los tiempo de demora según el número de Threads:

![Tabla 1.1](https://github.com/Adrianalb/Actividad-1.4-threads/blob/main/tabla.JPG)


Con esta tabla se realizó una gráfica en dónde se puede apreciar el tiempo en el eje horizontal y el número de threads en el eje vertical.

![Gráfica 1.1](https://github.com/Adrianalb/Actividad-1.4-threads/blob/main/grafica.JPG)

A simple vista se puede observar que el tiempo se decrementa mientras se va aumentando el número de threads.