# **UNIVERSIDAD LATINA DE COSTA RICA – BINGE-61 LABORATORIO DE MICROCONTROLADORES**
##  **Laboratorio 1: Selección de mensaje con botones**

**Luis Manuel Pineda Arredondo**

**I. DESCRIPCIÓN**

Con la ayuda de un arduino se generaran dos
mensajes diferentes en un medio virtual. Estos mensajes
se obtendrán al presionar cualquiera de los dos
interruptores.

**II. MATERIALES**

Para esta práctica se utilizaron los siguientes
materiales.

Cant. Material

1     Arduino

1     Protoboard

1     Leds

2     Interruptores

3     Resistencias variadas

9     Cables

**III. ESQUEMÁTICO**

<a href="http://es.tinypic.com?ref=2upfuj5" target="_blank"><img src="http://i57.tinypic.com/2upfuj5.png" border="0" alt="Image and video hosting by TinyPic"></a>

**IV. DESCRIPCIÓN DEL PROGRAMA REALIZADO**

Primeramente se declararon las entradas del
arduino que se van a utilizar, para definir su
correcta numeración y así declarar los pines, de
igual manera el estado de cada botón, el cual
se definir´a en ”0”. Luego se procede a definir
la velocidad de transmisión en el void setup.
Seguidamente se da inicio a la programación que
se quiere correr en el arduino, con la función void
loop, en la cual se asocian los botones físicos
con sus respectivas variables, y por medio de
un condicionamiento, se declara que si el botón
uno está en bajo, mostrar´a en pantalla el mensaje
”BottonUno”, y por el contrario, si el botón dos
está en bajo, el mensaje mostrado será ”BottonDos”.

`const int buttonPin1 = 11;`

`const int buttonPin2= 12;`

`const int ledPin = 13;`

`int buttonState1 = 0;`

`int buttonState2 = 0;`

`void setup()`

`{`

`Serial.begin(9600);`

`}`

`void loop()`

`{`

`buttonState1 = digitalRead(buttonPin1);`

`buttonState2 = digitalRead(buttonPin2);`

`if (buttonState1 == LOW)`

`{`

`Serial.println(”BottonUno”);`

`}`

`else if (buttonState2 == LOW)`

`{`

`Serial.println(”BottonDos”);`

`}`

`}`