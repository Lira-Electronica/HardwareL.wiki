
## **Sensor de proximidad**
***

Para esta etapa se utiliza un sensor infrarrojo para identificar a qué distancia se encuentra la baqueta al momento de tocar la tecla.

El modelo a usar es el _GP2Y0A21YK_ y sus características son:

* Medición de distancia: A partir de 10cm hasta 80cm.
* Average supply current: typical 30mA.
* Supply voltage (Vcc): 4.5V a 5.5V. 
* Output terminal voltage: -0.3V a (Vcc + 0.3)V.

La Lira tendrá una distancia de 45cm, a partir de ahí, el rango utilizado es desde 10cm hasta 45cm. Y para este rango se representará una octava correspondiente a la escala musical, para la representación de la lira se utilizará la _octava 5_.  El intervalo musical de octava no siempre tiene una relación de frecuencias de 2:1 como la octava "teórica".


## **Identificación de columnas**
***
En esta etapa se utiliza un sensor láser, el cual estará conformado por un par de _Fotodiodo_ y _Fototransistor_.

Las 12 notas de una octava, están separadas por lo que en música se denomina un semitono, y que es la mínima distancia tonal que puede haber entre dos notas cualesquiera. Una melodía es una sucesión de "notas", que hacen vibrar el aire a frecuencias distintas.

En este caso, el sensor láser se encarga de reconocer cual de las dos columnas se está tocando, la columna de sonidos naturales o la columna de los sostenidos.

El circuito de acondicionamiento utilizado en este caso es:



## **Canal de Adquisición**
***

