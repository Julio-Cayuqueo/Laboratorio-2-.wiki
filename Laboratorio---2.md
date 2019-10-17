## Resumen
El presente documento busca presentar elementos básicos   de una sistema de arduino, donde se crean tres circuitos, el primero busca encender y apagar un LED en un determinado tiempo, el segundo se varia la interesad de luz de LED a través de un potenciómetro y el tercero  se registra una lectura de la corriente en el circuito.

El informe consta en exponer un marco teórico del funcionamiento de una placa protoboard, ademas un apartados de los dispositivos utilizados, descripción paso a paso del procedimiento, además de indicar los resultados más relevantes como lo es la potencia de trabajo del LED, también se presenta la memoria de cálculo, así como una conclusión de los resultados obtenidos.

## Marco teórico 
La placa protoboard se utiliza para realizar conexiones  a un circuitos electrónicos, este tablero internamente se encuentra conectada siguiendo patrones de linea. Estas placa esta compuesta por diferentes componentes como los son el plásticos, aleaciones de cobres, estaño y fósforo.

La placa protoboard tiene dos zona de trabajo una que denomina buses o zona de alimentación y la otra  el canal central o zonas de conexiones. La zona de alimentación todos los orificios horizontales se encuentran conectada entre si, es decir, cualquiera de estos orificios  tiene el mismo potencial, lo que quiere decir que si en uno de estos orificio se conecta una terminal positivos cualquiera de la linea verticales quedara con esta misma tensión. 

La segunda zona se utiliza para realizar todas las combinaciones posibles de conexiones, dado que las terminales se encuentran conectada eléctricamente entre si, osea,  que las columnas son independiente entre si, con esta configuración los terminales se deben conectar de forma horizontal. 
![](https://github.com/Julio-Cayuqueo/Laboratorio-2-/blob/master/Imagen%20de%20apoyo/Placa%20protoboard.PNG)

## Elemento utilizados 
* Led
* Arduino uno
* Placa probard 
* resistencia de 3,3 ohm 
* Potenciómetro de 10 k  ohm 
* Cables de conexión 
* PC
* Cable USB

## Método experimental 

La experiencia consiste en un primer acercamiento al mundo de los arduino, para esto armaran tres circuitos para conocer el funcionamiento básico de este  tipo de sistemas, para ello se utilizara un led, resistencia de 3,3 ohm, potenciometro, placa probard, arduino uno y cables de conexión.

El primer circuito tiene como propósito encender y apagar un led, para ello se debe conectar la placa de arduino uno al PC a través de una cable USB, esta conexión tiene como objetivo de transferir corriente a la placa uno, luego con un  cable se conectara la placa uno a la placa probard, esta conexión se efectúa desde el pin 8 del arduino hasta  una fila de la terminal de la placa probard, a continuación desde la siguiente columna de la ranura conectada se conecta un cable para crear un punte a un ranura del canal central, posteriormente en esa misma dirección de la ultima conexión de la columna se conecta una punta de la resistencia y la otra punta se monta a una ranura que se encuentra la zona inferior de la primera conexión de la resistencia, luego se monta una led, para ello la punta mas corta se conecta en una ranura que se encuentre  en alguna columna de  la ultima conexión y la punta mas larga se conecta a una ranura de los buses de la placa probard, para finalizar desde la siguiente ranura se conecta una cable hasta un GND del arduino uno.

En este circuito se utilizo un tres programas, el primero denominado "BALINKLAB", el cual tiene como objetivo variar el tiempo de encendido del LED en un tiempo de 10 mili-segundo, el siguiente son el ciclo for y while, el cual buscar ir aumentando el tiempo de respuesta de encendido del LED.

![](https://github.com/Julio-Cayuqueo/Laboratorio-2-/blob/master/Circuitos/Papadeo.PNG) 

El segundo circuito encenderá un apagara un led con diferente intensidad de luz, para esto se mantiene conectado el arduino al pc, la siguiente  conexión  se realiza desde el pin 13 al una una ranura de la zona de buses de la placa probard, para ello se utilizara cables de conexión, posteriormente se crea un puente desde la zona de buses al canal central, desde esta ultima conexión en la  siguiente ranura el sentido horizontal se conecta una de las puntas del borde del potenciómetro y las otras dos punta se conecta sentida vertical, luego desde el sentido de la punta central del potenciómentre en la siguiente ranura se conecta una una resistencia,  luego se monta un led, el cual  punta mas corta se conecta en una ranura que se encuentre  en alguna columna de  la ultima conexión y la punta mas larga se conecta a una ranura de los buses de la placa probard, para finalizar desde la siguiente ranura se conecta una cable hasta un GND del arduino uno.

En este circuito se utilizo un tres programas, el primero denominado "BALINKLAB", el cual tiene como objetivo variar el tiempo de encendido del LED en un tiempo de 10 m
 
![](https://github.com/Julio-Cayuqueo/Laboratorio-2-/blob/master/Circuitos/Analogo-%20Parpadeo.PNG)


Por ultimo se realizo una lectura del potenciómetro para visualizar la variación de la corriente, para ello se mantiene conectado la placa uno al PC, luego desde una de las terminales análoga del arduino uno se conecta a la placa probard en una de las ranuras de los buses, posteriormente se realiza un puente desde la zona de buses hasta al canal central, a continuación desde la ultima conexión en el sentido horizontal de la placa se conecta una punta de potenciómetro, posteriormente se realiza un punte desde la ranura que se encuentra en la misma dirección de la punta central hasta una GND del arduino uno.

En este circuito se utilizo el programa "lecturaanalogafallida" con el propósito de ver la corriente que circula en el circuito.

![](https://github.com/Julio-Cayuqueo/Laboratorio-2-/blob/master/Circuitos/Analogo.PNG)

## Conclusión 

En base a los cálculos obtenidos en el apéndices, existe un problema, dado que los valores calculados indica que el LED debió quemarse ya que la resistencia utilizada debió corresponder a  160 ohm para limitar la corriente del circuito y no a 3,3 ohm, pero esto no sucedió en la experiencia y este fenómeno se debió a dos posibilidades, una a que la suposiciones realizada están erróneas, es decir, los valores utilizado en el calculo esta mal  o que sistema haya contado  con algún dispositivos que desconozco que permite impedir quemar el LED (muy poco probable), la potencia obtenida corresponde a 3,072 W.

Con respecto a los circuito creado, son de gran utilidad aun cuando esto sean básico por que muestran cosa clave de un arduino, la cuales son el manejo de un sistema a través de un interfaces (Arduino) para poder controlar la variación del tiempo  de luz del LED, esta simple configuración permite reconocer elemento útiles para aplicar a sistemas más complejos.

En síntesis, en esta experiencia se reconoció los elemento que utilizan para crear un sistema el cual es controlado por el arduino.  

## Apéndices 

Para determinar la potencia de trabajo del LED se utilizara la ley de ohm para efecto del calculo, pero en esta ocasión se utilizo un programa en la web para determinar los valores, el nombre de la pagina es inventble y su link es el siguiente [https://www.inventable.eu/paginas/LedResCalculatorSp/LedResCalculatorSp.html]

![](https://github.com/Julio-Cayuqueo/Laboratorio-2-/blob/master/Imagen%20de%20apoyo/Calculos.PNG)

El LED tiene  una caída de tensión y  eso corresponde a 1,8 v, entonces para determinar la resistencia se utiliza de ley de ohm, es decir.
*  Resistencia=3,2/ 0.02 =160 ohm

Pero en nuestro caso teníamos una resistencia de 3,3 ohm .

* Intensidad =3,2 v /3,3 ohm = 0,96 A

La potencia eléctrica es.

* Potencia = 3,2 * 0,96 =3,072 W (Laboratorio)
* Potencia = 3,2 * 0,02 =0,064 W (Teórico)