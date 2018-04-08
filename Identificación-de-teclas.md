
## **Sensor de proximidad**
***

En primer lugar, se utiliza un sensor infrarrojo para identificar la distancia a la que se encuentra la baqueta al tocar la tecla.

Este sensor se trabaja por reflexión, cuando la baqueta interrumpa la luz transmitida por el sensor, se detecta que está en el área delimitada por el sensor y en ese instante comienza el tiempo de medición. Y así, obtener la distancia antes mencionada.

El modelo a usar es el GP2Y0A21YK y sus características son:

* Medición de distancia: A partir de 10cm hasta 80cm.
* Average supply current: typical 30mA.
* Supply voltage (Vcc): 4.5V a 5.5V.
* Output terminal voltage: -0.3V a (Vcc + 0.3)V.


_Figura 2: Diagrama de Bloques del Sensor Infrarrojo Sharp(Imagen)_


_Figura 3: Imagen del Sensor Infrarrojo Sharp (Imagen)_

La Lira tiene un tamaño de 30cm y el rango utilizado para escala es desde 10cm hasta 30cm. Y se representará la quinta octava musical para la emisión de los sonidos de la lira. Se utilizaron dos sensores infrarrojos para representar la columna de los sonidos naturales y los sonidos sostenidos.

Se midió el voltaje correspondiente a distintas distancias elegidas como referencia, y a partir de esto se tomó el valor de ADC obtenido para cada uno. Con estos datos se realizó una tabla con la cual se graficaron los valores de distancia vs. ADC y se halló la ecuación de la tendencia exponencial de esta curva.

En primer lugar, para la columna derecha correspondiente a los sonidos naturales:


_Tabla 1: Valores para el sensor de sonidos naturales._


_Gráfico 1: Medidas de ADC vs Distancias del Sensor correspondiente a los Sonidos Naturales._

La ecuación exponencial obtenida es _distancia=0.6154∙e^(0.0078∙ADC)_, con esta ecuación se obtiene con mayor precisión las distancias para cada nota.

Luego, para la columna izquierda de los sonidos sostenidos, se hicieron las mismas mediciones hechas para la columna derecha:


_Tabla 2: Valores para el sensor de sonidos sostenidos._


_Gráfico 2: Medidas de ADC vs Distancias del Sensor correspondiente a los Sonidos Sostenidos._

La ecuación exponencial en este caso es _distancia=0.6041∙e^(0.0078∙ADC)_, con esta ecuación se obtiene con mayor precisión las distancias para cada nota.


## **Identificación de columnas**
***
En esta etapa se utiliza un sensor láser, el cual estará conformado por un par de _Fotodiodo_ y _Fototransistor_.

Las 12 notas de una octava, están separadas por lo que en música se denomina un semitono, y que es la mínima distancia tonal que puede haber entre dos notas cualesquiera. Una melodía es una sucesión de "notas", que hacen vibrar el aire a frecuencias distintas.

En este caso, el sensor láser se encarga de reconocer cual de las dos columnas se está tocando, la columna de sonidos naturales o la columna de los sostenidos.

El circuito de acondicionamiento utilizado está compuesto por:
* Para el fotodiodo: Vcc de 5V y una resistencia de 100Ω.
* Para el fototransistor: 
   1. Vcc de 5V y resistencia de 1kΩ.
   2. Un comparador, para convertir la señal analógica a una señal digital. En este caso se utiliza para la referencia un divisor de tensión para generar 4.36V y se compara con la salida del sensor laser.

[Sensor led](https://drive.google.com/file/d/19CbR2b930NFharWaw1SSZX3u-jbwTCiN/view?usp=sharing)
## **Canal de Adquisición**
***

