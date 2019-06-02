### Elementos básicos
En la zona más baja de la cadena de cualquier sistema IoT encontramos los siguientes elementos:
 - Sensor, captador o transductor
 - Registrador o dataloger
 - Sistema de comunicaciones
 - Mensaje

#### Sensor, captador o transductor
El elemento sensor, captador o tranductor es el elemento utilizado para convertir una señal física que es medida en una señal analótica medible (voltaje o intensidad) o bien en una señal digital (sensores intelgientes). 

#### Registrador o dataloger
El registrador/dataloger es un sistema encargado de recopilar la información medida por el sensor. consolidarla en un formato digital y finalmente transmitirla en un mensaje a través del sistema de comunicaciones utilizado (en IoT genralmente se utilizan comunicaciones inalambricas).

#### Sistema de comunicaciones
El sistema de comunicaciones es la infraestructura que proporciona el medio al dataloger para transmitir la información.

#### Menasje
El mensaje finalmente es la unidad de información que se transmite finalmente y que debe incluir toda la información necesaria para que el sistema recepctor, o el Edge sea capaz reconstruir el valor que inicialmente fué leido por el dispositivo.

### Transmisión de la información
Independientemente del sistema de comunicación empleado, NB-IoT, LoRa, Sigfox, wize u otros sistemas RF, lo importante es definir bien la información contenida en el mensaje. Para esto, lo importante es incluir las referencias necesarias para poder reconstruir la información que se pretendía transmitir, así como saber identificar a que particular objeto se refiere, pues no serviría de nada conocer el nivel de batería sin saber a que dispositivo se refiere, al igual que no serviría de nada conocer el nivel de plución sin no se sabe en que lugar se tomó la muestra. A partir de esta idea, se puede definir que en un mensaje, exisitrá una información mínima que siempre se requerirá para poder reconstruir toda la información necsaria realtiva sobrel a muestra en sí:

 - ID del dispositivo
 - Tipo de señal que se transmite
 - Valor de la muestra
 
Para poder conseguir estas transforamcioones lo primero es poder clasificar la información en función de los siguientes parámetros:
 - Tipo de dispositivo que la registra o emite: Es una caracterísitica física (que tipo de dispositivo se está útilizando)
 - ID del dispositivo que la emite: Identificador único del dispositivo para su tipo.
 - Señal del dispositivo: Dentro del dispositivo podemos tener más de una señal y necesitamos identificar a cual de las posibles señales que registra el dispositivo se refiere la muestra.
Lo que traduciremos a:
 - Nombre del elemento en nuestra organización: Será como nuestra organización se refiere al sistema (independientemente del disopsitvo que transmita la información, la registre o del sensor empleado).
 - Nombre de la señal: será el nombre que se da a la señal concreta.
 - Nombre cualificado de la señal: será el nombre cuyo resultado será una composición entre el nombre de la señal y el nombre organizacional (por ejemplo concatenar separando por puntos).
 