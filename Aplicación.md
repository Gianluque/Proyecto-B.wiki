## Videojuego Controlado por Puerto Serial
El objetivo del proyecto fue programar un videojuego controllable por información recibida via puerto serial. Para ello se utilizó el lenguaje de programación Python y las librerías “binascii”, “os”, “sys”, “serial” y “Pygame”. A continuación se detalla la filosofía de diseño utilizada y el esquema general del código.

###  Esquema de Diseño
El esquema de diseño divide el código en tres partes principales:
1)	Configuración inicial de parámetros.
2)	Adquisición de data.
3)	Ejecución de la aplicación.

### Configuración General de Parámetros
En esta etapa se importaron las librerías a utilizar y se configuraron las variables generales a usar en el juego. Esto incluye la creación e inicialiazción de los objetos “ship” y “stone” que representan al jugador y los obstáculos del juego respectivamente.

Adicionalmente, se incluyen las funciones para los objetos “player” “obstacle” “projectile” y “redrawWindow” basadas en los tutoriales para programación disponibles gratuitamente en el canal de YouTube “Tech With Tim”[1].
En la siguiente figura se puede apreciar el código para importar las imágenes y actualizar el directorio al local donde se encuentre guardado el código.

![imagen](https://user-images.githubusercontent.com/38341153/59985845-cbcf3980-9601-11e9-9e45-7ed7249b3fbf.png)

Es importante actualizar el directorio para asegurarse que el programa pueda encontrar las imágenes necesarias para la ejecución de la aplicación sin errores.
Finalmente, En la inicialización del programa se configuran parámetros generales para la ejecución de la aplicación como son: 
•	El tamaño de la ventana de la aplicación.
•	Coordenadas base para el jugador.
•	Variables de contéo y auxiliares.
•	Carga de imágenes para el jugador y fondo de juego que se pueden apreciar en las siguientes figuras.

![imagen](https://user-images.githubusercontent.com/38341153/59985867-eacdcb80-9601-11e9-8915-a3d6a1611855.png)
![imagen](https://user-images.githubusercontent.com/38341153/59985876-f1f4d980-9601-11e9-8544-f3cf4b75ce19.png)

### Adquisición de Data
La adquisición de data serial para controlar el jeugo se realizó mediante la aplicación de dos librerías:
•	“serial” para configurar el objeto puerto, abrirlo, adquirir los datos entrantes y flushearlo periódicamente.
•	“binascii” para poder procesar los bytes de data y realizar el desenamscaramiento de la información asíncrona.
La trama entrante llega en 5 bytes de la siguiente forma:
![imagen](https://user-images.githubusercontent.com/38341153/59985914-2a94b300-9602-11e9-8c51-38f1c633130e.png)

Donde el 0 en el bit más significativo del byte 1 marca la diferencia para reconocimiento con respecto a los 1 de los demás bytes. "d1,2,3” son 3 bits reservados para 3 posibles canales digitales de los que se utilizaron 2.
La data luego de ser desentramada debe quedar de la siguiente manera:

![imagen](https://user-images.githubusercontent.com/38341153/59985930-439d6400-9602-11e9-91cc-f9ed02a704f5.png)
![imagen](https://user-images.githubusercontent.com/38341153/59985934-51eb8000-9602-11e9-966e-dc5de18d281e.png)

El desentramado y adquisición se realizó mediante la función “serialGet(puerto,flush timer)” que recibe como entrada el objeto puerto por el que llega la data y un valor de contador predeterminado que indica si debe realizar un flusheo al puerto serial.
Como salidas la función retorna: 
•	Un entero que depende de la data del canal analógico 1.
•	Un entero que depende de la data del canal analógico 2.
•	El valor del canal digital 1.
•	El valor del canal digitall 2.
•	El contador de flusheo recibido que puede estar reseteado a su valor inicial o con 1 menos dependiendo de si se realizó el flusheo o no.
Ejecución de la Aplicación
La aplicación se ejecuta en un ciclo while que se mantiene mientras la variable “run” se mantenga como “True” en ella se:
1)	Crean y mueven los proyectiles, obstáculos, fondo y personaje del jugador.
2)	Verifica si coinciden las coordenadas de los obstáculos con el jugador o proyectiles para terminar el juego o eliminar el obstáculo/proyectil y aumentar el score respectivamente.
3)	Adquiere data de serial llamando la función serialGet().
4)	Verifica según la data adquirida si el jugador “salta”, “dispara”, “pone en pausa el juego” o lo “cierra” mediante los valores recibidos por el canal analógico 1, canal analógico 2, canal digital 1 y canal digital 2 respectivamente.
