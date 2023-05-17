# Criterios de diseño del circuito 

## A la hora de realizar el diseño de nuestro WALL-E se tuvieron en cuenta los requerimiento y condiciones para su desarrollo los cuales fueron:
*** 

>### Que el sistema contara con un interruptor para encender y apagar a WALL-E, evitando el uso de dip switch o switch simple. Además, se debía incluir indicadores luminosos (LEDs) para señalar cuando WALL-E estuviera encendido y en funcionamiento.
>### Asimismo, fue necesario incorporar una fuente de alimentación portátil con un regulador de voltaje (Zener) para garantizar un suministro estable de energía.
>### Para permitir que WALL-E siguiera la luz colocada al frente, se utilizarán fotodiodos. Estos componentes perdieron capturar la luz y que el robot se desplace en su dirección.
>### El diseño del circuito electrónico además de lo antes mencionado hizo uso de los elementos resistivos y capacitivos necesarios, así como motores. Sin el uso de circuitos integrados (chips), tarjetas con microcontroladores, dip switch o switch simple.

## Posterior a esto, se realizó diferentes simulaciones iniciales para observar cual era el diseño más optimo, utilizando herramientas como tinkercad y proteus como lo podemos observar en la siguiente imagen.
****

![image](https://github.com/MariaPaulaAcero/Proyecto-WALL-E-Prado-Valderrama-Acero/assets/78038428/3f1c3586-6ef9-40e7-b174-c398d4c0b104)

### En la imagen anterior observamos dos simulaciones de diodos Zener uno de 5.1volteos y otros de 7.5voleteos que fue el que se utilizo en el circuito final.

### Durante el proceso de diseño de nuestra solución, exploramos diversas ideas. Una de ellas fue utilizar diodos zener conectados a un amplificador 741, utilizando su voltaje de entrada, y un fotodiodo en la entrada inversora. En la salida de este circuito conectaríamos un motor. Sin embargo, encontramos que este diseño no suministraba la corriente suficiente para que el motor funcionara adecuadamente a la hora de detectar luz en alguno de los fotodiodo.

### Posteriormente, consideramos otra opción consistente en utilizar tres fotodiodos. Uno de estos fotodiodos se encargaría de mover hacia adelante a nuestro robot, y contaría con su propio diodo zener de 7.5 voltios. Los otros dos fotodiodos serían responsables de determinar la dirección de nuestro WALL-E, utilizando un único diodo zener de 5.1 voltios. En este diseño, cada fotodiodo estaría conectado a su respectivo motor. Sin embargo, también encontramos que esta solución no era lo suficientemente óptima.

### Finalmente, llegamos a nuestra idea final: el uso de dos diodos zener para regular la energía proveniente de nuestra batería de nueve voltios hacia los dos fotodiodos (uno por cada motor). Además, utilizamos dos transistores para cada motor, uno de ellos como inversor para controlar el encendido y apagado, mientras que el fotodiodo actuaba como amplificador.

### Esta última propuesta nos permitió obtener un diseño más eficiente y óptimo para el funcionamiento de nuestro robot WALL-E.

### Ahora bien, lo antes mencionado se realizó con el fin, de poder evidenciar que materiales se podrían implementar para el correcto funcionamiento de nuestro robot. 

### Así mismo, se logró conocer los materiales que se iban a utilizar para la elaboración de nuestra solución. Estos se eligieron con base en los criterios de diseño como lo es la funcionalidad que iba a tener dicho robot, simplicidad evitando el uso de microcontroladores o integrados y según las normas o requerimientos antes mencionados en la guía brindada por el profesor. Estos materiales son: 

* 2 diodos Zener 7.5v de 1/2Watts
* 2 fotodiodos tanto emisores como receptores
* 2 transistores NPN 2n2222A (Amplificador)
* 2 transistores NPN BC548 (Inversor NOT)
* Resistencias de 1kΩ con 5% de tolerancia.
* Resistencias de 100kΩ con 5% de tolerancia
* Resistencias de 360Ω con 5% de tolerancia
* Resistencias de 47Ω con 5% de tolerancia
* Resistencias de 30Ω con 5% de tolerancia
* Batería de 9volteos
* 2 motores reductores de 3-9volteos 


****

### El trabajo en equipo fue fundamental para llevar a cabo la adquisición de los componentes necesarios, la conexión del circuito, la generación de ideas, la construcción de WALL-E y la búsqueda de información. Gracias a esta colaboración, pudimos cumplir con la entrega puntual y lograr una completa elaboración de este robot seguidor de luz.
