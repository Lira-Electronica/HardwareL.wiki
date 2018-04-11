Esta etapa se emplea como protección del DEMOQE18 de circuitos externos, es decir, de los circuitos utilizados para los sensores.

Se utilizaron dos acondicionamientos, uno para los sensores analógicos y otro para los sensores digitales.

Estos circuitos tienen las siguientes características:

### **Circuito de acondicionamiento para los sensores analógicos:**
***
Se utilizó un el integrado LM324 para el circuito de acondicionamiento, a continuación se presenta el Datasheet:
 
![Datasheet LM324](https://github.com/Lira-Electronica/HardwareL/blob/master/Datasheet%20LM324.PNG)

_**Datasheet 1: Amplificador LM324**_
##
![Conexiones LM324](https://github.com/Lira-Electronica/HardwareL/blob/master/Pines%20LM324.PNG)

_**Figura 1: Pines del amplificador LM324**_
##
Para el acelerómetro de 2 ejes se utilizó la configuración con la resistencia de 200Ω y el diodo zener. En este caso, el voltaje en la salida del circuito de acondicionamiento, se mantuvo cercano a los 2V, por lo que la tensión de salida obtenida cuando se caracterizó el circuito por sí sólo no disminuyó.

En el caso de los dos sensores infrarrojos, se utilizó la segunda configuración con el divisor de tensión con las resistencias de 15kΩ y 22kΩ, en donde el mayor voltaje obtenido disminuyó de 3.1V a 1.5V aproximadamente.
Las simulaciones de estos circuitos son las obtenidas en la _**Figura 3**_.

![Circuito acondicionamiento sensores analógicos](https://github.com/Lira-Electronica/HardwareL/blob/master/Circuito%20de%20acondicionamiento%20analogicos.PNG)
 
_**Figura 2: Circuito de acondicionamiento para los sensores analógicos**_
##

![Simulacion circuito acondicionamiento analogicos](https://github.com/Lira-Electronica/HardwareL/blob/master/Simulacion%20Circuito%20Acondicionamiento%20Anal%C3%B3gicos.PNG)

_**Figura 3: Simulación del circuito de acondicionamiento para los sensores analógicos (Azul=Salida Eje X, Rojo= Eje Y, Verde= Salida Infrarrojo Sonidos Sostenidos y Rosado=Salida Infrarrojo Sonidos Naturales)**_
##


### **Circuito de acondicionamiento para los sensores digitales:**
***
En este caso se utilizó el integrado HD74LS04P, que tiene las siguientes características:

![Datasheet HD74LS04P](https://github.com/Lira-Electronica/HardwareL/blob/master/Datasheet%20HD74LS04P.JPG)

_**Datasheet 2: Inversor HD74LS04P**_
 ##

![pines HD74LS04P](https://github.com/Lira-Electronica/HardwareL/blob/master/Pines%20HD74LS04P.JPG)

_**Figura 4: Pines del Inversor HD74LS04P**_
##

Para el sensor Fotoeléctrico de las notas sostenido, se utilizó la configuración con el divisor de tensión de 15kΩ y 22kΩ en serio con la resistencia de 200Ω y el zener. Se obtuvo una tensión aproximada de 3V.

Para el sensor Fotoeléctrico de las notas naturales y el sensor Efecto Hall, se usó la configuración con el divisor de tensión de 15kΩ y 22kΩ en serie con la resistencia de 200Ω y el zener. En este caso, se obtuvo una tensión de 3V aproximadamente.

Estos circuitos se simularon y los resultados obtenidos se encuentran en la _**Figura 6**_.

![Circuito de acondicionamiento de los sensores digitales](https://github.com/Lira-Electronica/HardwareL/blob/master/Circuito%20de%20acondicionamiento%20digitales.PNG)

_**Figura 5: Circuito de acondicionamiento para los sensores digitales**_
##

![Simulacion del circuito de acondicionamiento circuito digitales](https://github.com/Lira-Electronica/HardwareL/blob/master/Simulacion%20Circuito%20Acondicionamiento%20Digitales.PNG)

_**Figura 6: Simulación del circuito de acondicionamiento para los sensores digitales (Amarillo=Salida Fotodiodo y Fototransistor Sonidos Sostenidos, Verde= Salida Sensor Efecto Hall y Rojo= Salida Fotodiodo y Fototransistor Sonidos Naturales)**_


***
Por último, en las Figuras 7 y 8 se realizaron los circuitos esquemáticos correspondientes a las conexiones de los sensores y los canales de acondicionamiento analógicos o digitales, según sea el caso.

![Circuito acondicionamiento canales analógicos con sensores](https://github.com/Lira-Electronica/HardwareL/blob/master/Circuito%20acondicionamiento%20canales%20anal%C3%B3gicos%20con%20sensores.PNG)

_**Figura 7: Circuito de adquisición correspondiente a los canales analógicos**_
##
![Circuito acondicionamiento canales digitales con sensores](https://github.com/Lira-Electronica/HardwareL/blob/master/Circuito%20acondicionamiento%20canales%20digitales%20con%20sensores.PNG)

_**Figura 8: Circuito de adquisición correspondiente a los canales digitales**_
##
##
##
[Regresar a la página anterior](https://github.com/Lira-Electronica/Inicio/wiki)