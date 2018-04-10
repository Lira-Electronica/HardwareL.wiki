***
## **Volumen**
***

Para el control del volumen del sonido de la Lira, se utilizó un acelerómetro de 2 ejes. 

![acelerómetro 2 ejes](https://github.com/Lira-Electronica/HardwareL/blob/master/Aceler%C3%B3metro%20de%202%20ejes.PNG)

_**Figura 1: Sensor Acelerómetro de 2 ejes**_
###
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
Para obtener distorsión se utilizará un sensor Efecto Hall, este se encarga de medir la fuerza de los campos magnéticos, reemplaza al potenciómetro mecánico. El principio del amplificador controlado por voltaje, se basa en el hecho de que la ganancia puede variar la tensión de control procedente del sensor Hall. Además, no tiene el ruido típico que sí tiene el potenciómetro.


