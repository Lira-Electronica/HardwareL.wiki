
## **Sensor de proximidad**
***

En primer lugar, se utiliza un sensor infrarrojo para identificar la distancia a la que se encuentra la baqueta al tocar la tecla.

Este sensor se trabaja por reflexión, cuando la baqueta interrumpa la luz transmitida por el sensor, se detecta que está en el área delimitada por el sensor y en ese instante comienza el tiempo de medición. Y así, obtener la distancia antes mencionada.

El modelo a usar es el GP2Y0A21YK y sus características son:


* Medición de distancia: A partir de 10cm hasta 80cm.
* Average supply current: typical 30mA.
* Supply voltage (Vcc): 4.5V a 5.5V.
* Output terminal voltage: -0.3V a (Vcc + 0.3)V.

![Diagrama Sharp](https://github.com/Lira-Electronica/HardwareL/blob/master/Diagrama%20de%20Bloques%20de%20Sharp.JPG)

_Figura 2: Diagrama de Bloques del Sensor Infrarrojo Sharp(Imagen)_

![Conexiones Sharp](https://github.com/Lira-Electronica/HardwareL/blob/master/Sharp%20Conexiones.JPG)

_Figura 3: Imagen del Sensor Infrarrojo Sharp (Imagen)_

La Lira tiene un tamaño de 30cm y el rango utilizado para escala es desde 10cm hasta 30cm. Y se representará la quinta octava musical para la emisión de los sonidos de la lira. Se utilizaron dos sensores infrarrojos para representar la columna de los sonidos naturales y los sonidos sostenidos.

Inicialmente, se midió el voltaje máximo que proporciona el sensor, así verificar que no sobrepase los 3V que soporta el DEMOQE. Se utilizó la siguiente configuración:

![Conexiones Sharp](https://github.com/Lira-Electronica/HardwareL/blob/master/pines%20Sharp.JPG)

_Figura 4: Conexiones del sensor._

Una de las características de este sensor, es que para distancias menores que 10cm los valores de tensión obtenidos tienen altas variaciones y por lo tanto no se suele utilizar este rango de distancias.

![Caracterizaciones Sharp](https://github.com/Lira-Electronica/HardwareL/blob/master/Tabla%20caracteristicas%20sharp.JPG)

_Tabla 1: Características del sensor Sharp._

![Grafico caracterizaciones Sharp](https://github.com/Lira-Electronica/HardwareL/blob/master/Grafico%20Caracteristicas%20Sharp.JPG)

_Gráfico 1: Características de salida del sensor Sharp._

Los valores de tensión obtenidos sobrepasan los 3V, por lo que se debe pasar este sensor por el canal de acondicionamiento y de esta manera tener valores de tensión menores, así proteger el DEMOQE.

![Tabla Sharp luego del canal de acondicionamiento](https://github.com/Lira-Electronica/HardwareL/blob/master/Tabla%20Caracteristicas%20Sharp%20luego%20del%20canal%20de%20acondicionamiento.JPG)

_Tabla 2: Características del sensor Sharp en la salida del canal de acondicionamiento._

![Grafico Sharp luego del canal de acondicionamiento](https://github.com/Lira-Electronica/HardwareL/blob/master/Grafico%20Caracteristicas%20Sharp%20luego%20del%20canal%20de%20acondicionamiento.JPG)

_Gráfico 2: Características de salida del sensor Sharp._

Luego de verificar que el voltaje no sobrepasara los 3V, se procedió a conectar el sensor con la etapa del canal de adquisición al DEMOQE, así obtener valores ADC para cada medida. Con el voltaje correspondiente a distintas distancias elegidas como referencia, se tomó el valor de ADC obtenido para cada uno. Así, se realizó una tabla para graficar los valores de distancia vs. ADC y se halló la ecuación de la tendencia exponencial de esta curva.

En primer lugar, para la columna derecha correspondiente a los sonidos naturales:

![Tabla sonidos naturales](https://github.com/Lira-Electronica/HardwareL/blob/master/Tabla%20Sharp%20Sonidos%20Naturales1.JPG)

_Tabla 3: Valores para el sensor de sonidos naturales._

![Grafico sonidos naturales](https://github.com/Lira-Electronica/HardwareL/blob/master/Grafico%20Sharp%20Sonidos%20Naturales1.JPG)

_Gráfico 3: Medidas de ADC vs Distancias del Sensor correspondiente a los Sonidos Naturales._

La ecuación exponencial obtenida es![ecuacion naturales](https://github.com/Lira-Electronica/HardwareL/blob/master/ecuacion%20para%20la%20caracterizacion%20sensor%20sharp%20naturales.JPG), con esta ecuación se obtiene con mayor precisión las distancias para cada nota.

Luego, para la columna izquierda de los sonidos sostenidos, se hicieron las mismas mediciones hechas para la columna derecha:

![Tabla sonidos sostenidos](https://github.com/Lira-Electronica/HardwareL/blob/master/Tabla%20Sharp%20Sonidos%20Sostenidos1.JPG)

_Tabla 4: Valores para el sensor de sonidos sostenidos._

![Grafico sonidos sostenidos](https://github.com/Lira-Electronica/HardwareL/blob/master/Grafico%20Sharp%20Sonidos%20Sostenidos1.JPG)

_Gráfico 4: Medidas de ADC vs Distancias del Sensor correspondiente a los Sonidos Sostenidos._

La ecuación exponencial en este caso es ![ecuacion sostenidos](https://github.com/Lira-Electronica/HardwareL/blob/master/ecuacion%20para%20la%20caracterizacion%20sensor%20sharp%20sostenidos.JPG), con esta ecuación se obtiene con mayor precisión las distancias para cada nota.

***
## **Identificación de columnas**
***
En esta etapa se utiliza un sensor láser, conformado por un par de Fotodiodo y Fototransistor.

Las 12 notas de una octava, están separadas por lo que en música se denomina un semitono, y que es la mínima distancia tonal que puede haber entre dos notas cualesquiera. Una melodía es una sucesión de "notas", que hacen vibrar el aire a frecuencias distintas.

En este caso, el sensor láser se encarga de reconocer cuál de las dos columnas se está tocando, la columna de sonidos naturales o la columna de los sostenidos.

El emisor utilizado es el Fotodiodo NTE30047:

* Forward Voltage(Vf):
1. Máximo: 1.45V.
2. Típico: 1.25V.
* Forward current (If):
1. Pico: 2A. 
2. Continuo: 150mA.


_Figura 5: Fotodiodo NTE30047._

El receptor que se utilizó es el Fototransistor XRNI53W:

* Voltaje de ruptura colector-emisor: 30V.
* Voltaje de ruptura emisor- colector: 5V
* Vce(saturación): 0.8V
* Iceo: 100nA.


_Figura 6: Fototransistor XRNI53W._

El circuito de acondicionamiento utilizado está compuesto por:

* Para el fotodiodo: Vcc de 5V y una resistencia de 100Ω.
* Para el fototransistor: Vcc de 5V y resistencia de 1kΩ.

_Figura 7: Configuración para un sensor laser conformado por un par de Fotodiodo y Fototransistor._

Con la configuración de la Figura 7, se obtiene la interrupción necesaria para indicar cual sonido se quiere entonar si los sostenidos o los naturales, pero para procesar esta señal y así convertirla de analógica a digital, se utiliza un comparador LM311. Para tener una tensión de referencia de 4.36V, se realiza un divisor con 1kΩ y 6.8kΩ, así se compara con la salida del receptor. Entonces, mientras conduzca se tendrán 5V a la salida del comparador y cuando se interrumpa serán 0V. Por lo que se utiliza la configuración de la Figura 8.


_Figura 8: Circuito de la configuración del sensor láser con el circuito de acondicionamiento correspondiente para generar una señal de 0V o 5V si esta es interrumpida o no._

[Sensor led](https://drive.google.com/file/d/19CbR2b930NFharWaw1SSZX3u-jbwTCiN/view?usp=sharing)

