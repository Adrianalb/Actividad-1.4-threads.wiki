***Welcome to the Actividad-1.4-threads wiki!***

Mediante el código de integral definida por método del trapecio (paralelizado) se analiza el número de threads óptimo para su solución usando 1x10^8 puntos en el intervalo de [0,1] de la función 4/(1+x^2)

El programa se realizó en C

Usando la librería <omp.h>


Con un número de pasos = 100000000 para tener un resultado más exacto de la integral ecaluada por el metodo de trapecios.

Especificaciones de la PC:
* i7-7700HQ
* 4 núcleos
* 8 hilos
* Windows 10
* 16gb de RAM


En la ejecución del programa se imprime el resulado de evaluar la integral y tambien el número de Threads y el tiempo que tomó.

![*Ejemplo de Ejecución*](https://github.com/Adrianalb/Actividad-1.4-threads/blob/main/Ejecuciones.JPG)

*Ejemplo de Ejecución*


Se realizo una gráfica mostrando la forma en que cada uno de los threads solicitados atiende el llamado de servicio. 

Se obtuvo la siguiente tabla registrando los tiempo de demora según el número de Threads:

![Tabla 1.1](https://github.com/Adrianalb/Actividad-1.4-threads/blob/main/tabla.JPG)

*Tabla 1.1*


Con esta tabla se realizó una gráfica en dónde se puede apreciar el tiempo en el eje horizontal y el número de threads en el eje vertical.

![Gráfica 1.1](https://github.com/Adrianalb/Actividad-1.4-threads/blob/main/grafica.JPG)

*Gráfica 1.1*

**Conclusión:**

A simple vista se puede observar que el tiempo se decrementa mientras se va aumentando el número de threads.

Si tenemos una menor cantidad de threads, cada threads puede tener una mayor cantidad de memoria compartida y constante, pero con una pequeña cantidad de threads tenemos menos oportunidad de ocultar la latencia de acceder a la memoria global.