***
## **Volumen**
***

Para el control del volumen del sonido de la Lira, se utilizó un acelerómetro de 2 ejes. 

![acelerómetro 2 ejes](https://github.com/Lira-Electronica/HardwareL/blob/master/Aceler%C3%B3metro%20de%202%20ejes.PNG)

_**Figura 1: Sensor Acelerómetro de 2 ejes**_
###
Las características del acelerómetro de 2 ejes son las siguientes:

![datasheet acelerometro 2 ejes](https://github.com/Lira-Electronica/HardwareL/blob/master/Datasheet%20Acelerometro%202%20ejes.PNG)

_**Datasheet 1: Acelerómetro de 2 ejes.**_
##
![diagrama de bloques acelerómetro 2 ejes](https://github.com/Lira-Electronica/HardwareL/blob/master/Diagrama%20de%20Bloques%20del%20acelerometro%20de%202%20ejes.PNG)

_**Figura 2: Diagrama de Bloques del Acelerómetro de 2 ejes.**_


Con este sensor se mide el cambio de amplitud de la onda sonora, de tal manera que, al ocurrir dicho cambio, se habilite una amplitud mayor o menor según sea el caso. El acelerómetro mide la aceleración en un determinado eje de coordenadas, en este caso eje X y Y. 

Al cambiar la dirección en la cual apunta sensor, es decir el ángulo en el que este se encuentre respecto a alguno de los ejes, este medirá el cambio de aceleración en los ejes correspondientes y la lira emitirá el sonido correspondiente a esa posición.

Se eligieron cuatro ángulos para el cambio de volumen del sonido emitido y se midió el voltaje en estos puntos, comprobando que éste no aumentaba de 2V. A partir de esto, se conectó el acelerómetro al canal de adquisición y a su vez al DEMOQE. Luego, se adquirieron los valores del ADC y se caracterizó el sensor para los valores elegidos de los ángulos, se realizó una curva con estos valores y se halló la tendencia lineal de la misma.

![tabla acelerometro 2 ejes](https://github.com/Lira-Electronica/HardwareL/blob/master/Tabla%20Aceler%C3%B3metro%202%20ejes.JPG)

_**Tabla 1: Valores caracterizados del sensor acelerómetro de 2 ejes.**_
##

![grafico acelerometro 2 ejes](https://github.com/Lira-Electronica/HardwareL/blob/master/grafico%20aceler%C3%B3metro%20de%202%20ejes.PNG)

_**Gráfico 1: Medidas de ADC vs. Ángulos correspondientes al acelerómetro de 2 ejes.**_
##

## **Distorsión**
***
En esta etapa se emplea distorsión controlada del sonido, en música suele denominarse como overdrive, este sonido es característico del genero Rock, y usualmente se utiliza en guitarras eléctricas, con el fin de dotarles un sonido más característico de la música popular moderna. Esta saturación puede abarcar desde algo muy ligero, hasta un sonido denso y borroso a la vez, cuya tonalidad se hace casi irreconocible en comparación con la señal original. Dicha distorsión se produce por una sobreamplificación o saturación de la corriente de salida de la misma.

Por lo general, al utilizar soft clipping los armónicos pares de la onda sonora tienen una mejor relación armónica y su sonido es más afinado y agradable que en el caso de los armónicos impares.

Se utilizará un sensor Efecto Hall para generar el efecto de distorsión, este sensor se encarga de medir la fuerza de los campos magnéticos. El principio del amplificador controlado por voltaje, se basa en el hecho de que la ganancia puede variar la tensión de control procedente del sensor Hall.  Si fluye corriente por un sensor Hall y se aproxima a un campo magnético que fluye en dirección vertical al sensor, entonces el sensor crea un voltaje saliente proporcional al producto de la fuerza del campo magnético y de la corriente. Por lo que este voltaje se usará para obtener la distorsión del sonido al acercarle un imán.

![sensor efecto hall](https://github.com/Lira-Electronica/HardwareL/blob/master/Sensor%20Efecto%20hall.JPG)

_**Figura 2: Sensor Efecto Hall**_
##

Este sensor posee las siguientes características:


![datasheet efecto hall](https://github.com/Lira-Electronica/HardwareL/blob/master/Condiciones%20de%20operacion%20Sensor%20Hall.JPG)

_**Datasheet 2: Sensor de Efecto Hall**_
##

![conexiones efecto hall](https://github.com/Lira-Electronica/HardwareL/blob/master/Pines%20Efecto%20Hall.JPG)

_**Figura 3: Pines del Sensor Efecto Hall**_
##
Por lo general, los sensores Hall funcionan con voltajes de suministro superiores a 3 V, sin embargo, por debajo de los 3.8 V, algunas características pueden estar fuera de las especificaciones. Como se cuenta con dos alimentaciones, 3V y 5V, se opera con la segunda tensión de alimentación.

Para usar este sensor, se debe utilizar una configuración específica con una resistencia de Pull Up, porque si no se utiliza esa resistencia no se tendrá nunca un voltaje a la salida del sensor. Cuando el sensor esté en conducción se tendrá un corto en la salida y no el voltaje deseado y por otro lado, cuando no conduzca se tendrán 0V en la salida. Razones por la cual se utiliza una resistencia de 10kΩ y así en la salida el tener voltaje de Vcc proporcionado. 

La configuración utilizada frecuentemente es la que se muestra en la _Figura 4_.

![configuracion Pull Up Efecto hall](https://github.com/Lira-Electronica/HardwareL/blob/master/Configuracion%20Efecto%20Hall.JPG)

_**Figura 4: Configuración del sensor Efecto Hall**_
##

Se caracterizó este sensor con la configuración de la _Figura 4_ y se obtuvo una tensión de 5V a la salida. Luego, se conectó a la etapa de adquisición y el voltaje no sobrepasaba los 3V, entonces se obtuvo una tensión segura para conectar al DEMOQE.
##
##
##
[Regresar a la página anterior](https://github.com/Lira-Electronica/Inicio/wiki)