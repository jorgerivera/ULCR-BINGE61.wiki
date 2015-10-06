### UNIVERSIDAD LATINA DE COSTA RICA – BINGE-61 LABORATORIO DE MICROCONTROLADORES
### Laboratorio 2: ADC + LiquidCrystal

**Luis Manuel Pineda Arredondo, Warner Durán Acuña**

**I. Descripción**

Se leerá el valor de un potenciómetro utilizando el convertidor Analógico a Digital y se mostrará el resultado en una pantalla de cristal líquido con un mensaje apropiado.
Además el proyecto contará con un led que parpadeará a una frecuencia de 1Hz de forma constante.

**II. Materiales**

	Cantidad  Material
	2 	   Arduino 		
	2	   Protoboard 		
	2	   Leds			
	4	   Potenciómetros	
	2	   LCD
	2	   Resistencias variadas 
	42	   Cables		

**III. Esquemático**

<a href="http://es.tinypic.com?ref=dzdr3k" target="_blank"><img src="http://i62.tinypic.com/dzdr3k.png" border="0" alt="Image and video hosting by TinyPic"></a>

**IV. Descripción del programa realizado**

_IV-A. Programa sin máquina de estados_

Primero se hizo un programa sin máquina de estados, en la cual para iniciar se  llama la librería del LCD de 16x2 en la que a su vez se declaran su salidas con el Arduino. Después se declara la salida del potenciómetro, que servirá para medir el valor de la resistencia del mismo, por último se declara el puerto del LED que va parpadear a una frecuencia de 1Hz. 
Seguidamente en el “void setup”, se definen las dimensiones del LCD, luego en la primera fila del LCD se imprime la palabra “Resistencia” y se asigna como salida el pin al que se va conectar el LED que parpadea.
Después en el “void loop” se realiza una lectura analógica en el Pot1, en seguida se envía el valor del curso e imprime en el LCD un espacio para provocar un refrescamiento en la pantalla. Luego, se envía nuevamente el valor del cursor y se imprime el valor que tenga Pot1.
Por último entra la programación del LED. Primero se asigna el puerto al que está conectado el LED y se le da un estado “alto”, en la cual se pone un delay de medio segundo. Seguidamente,  se vuelve asignar otra vez el pin del LED, pero esta vez se le da un estado “bajo”,  e igualmente se le da un delay de medio segundo para de esta manera completar el ciclo de 1Hz.

`#include ((LiquidCrystal.h))`

`LiquidCrystal lcd(12,11,5,4,3,2);`

`int sensorPin1 = A0;`

`int Pot1 = 0;`

`int pinLED = 7;`

`int LED;`

`void setup()`

`{`

`lcd.begin(16, 2);`

`lcd.clear();`

`lcd.print(Resistencia”);`

`pinMode (7, OUTPUT);`

`}`

`void loop()`

`{`

`Pot1 = analogRead(sensorPin1);`

`lcd.setCursor(0,1);`

`lcd.print();`

`lcd.setCursor(0,1);`

`lcd.print(Pot1);`

`digitalWrite(7,HIGH);`

`delay(500);`

`digitalWrite(7,LOW);`

`delay(500);`

`}`

_IV-B. Programa con máquina de estados_

En la sección de declaración de variables, se hace lo mismo que en el programa sin máquina de estados, con la excepción de que hay que agregar dos cosas. La primera, es que se asigna una variable de estado y una variable de cambio para las máquinas de estado. La segunda cosa a realizar es la asignación de una función de tiempo, para poder tomar el tiempo exacto que va tardarse en apagar el LED u encender sin la necesidad de hacer un delay.
Posteriormente en el “void setup” se ejecuta nuevamente lo mismo que el programa sin máquina de estados, con la excepción de que se agregan dos líneas: “estado=1”  y “cambio=1”. Estas se utilizan para inicializar las máquinas de estado en el estado uno, ya que no queremos que se inicien en otro estado.
Luego en el “void loop”, se definen 2 procesos, uno para la máquina de estados del LED y otro para la máquina de estados del LCD con el potenciómetro. Primero se crea un switch para el proceso del potenciómetro con el LCD, el cual se divide en cinco casos. En el primer caso se lee el valor de resistencia del potenciómetro y se guarda en la variable “Pot1”, luego se pasa al estado dos. En el segundo caso se hace un posicionamiento del cursor y se pasa al estado tres. En el tercer caso lo que se hace es una limpieza de la pantalla de LCD; esto para evitar que los números se corran o que aparezca un valor incorrecto en la pantalla. Luego se pasa al estado cuatro. En el cuarto caso se vuelve a hacer un posicionamiento del cursor y se pasa al estado cinco. Por último en el quinto y último caso, se imprime el valor del Pot1 en la pantalla del LCD y se retorna al estado uno.
Después se crea otro switch para la máquina de estados del LED, la cual se divide en 4 casos. En el primer caso se enciende el LED, luego se pasa al estado dos y valor de tiempo actual del dispositivo se guarda en la variable "ultimocambio". En el segundo caso se coloca una condición, para que esta condición se cumpla, tienen que transcurrir quinientos milisegundos después del valor que estaba guardado en ultimocambio. Al cumplirse los quinientos milisegundos, se pasa al estado tres. En el tercer caso, se apaga el LED, pasa al estado cuatro y se lee el valor de tiempo actual del dispositivo para guardarlo nuevamente en la variable ultimocambio. Finalmente, en el cuarto caso, se coloca otra vez una condición al igual que el segundo caso, en la que al transcurrir quinientos milisegundos en tiempo guardado en ultimocambio, la condición retorna al estado uno.

`#include ((LiquidCrystal.h))`

`LiquidCrystal lcd(12,11,5,4,3,2);`

`int sensorPin1 = A0;`

`int Pot1 = 0;`

`int pinLED = 7;`

`int LED;`

`int estado;`

`int cambio;`

`unsigned long ultimocambio;`

`void setup()`

`{`

`lcd.begin(16, 2);`

`lcd.clear();`

`lcd.print(Resistencia”);`

`pinMode (7, OUTPUT);`

`estado=1;`

`cambio=1;`

`}`

`void loop()`

`{`

`MaqLED();`

`MaqProceso();`

`}`

`void MaqProceso()`

`{`

`switch(cambio)`

`{`

`case 1:`

`Pot1 = analogRead(sensorPin1);`

`estado=2;`

`break;`

`case 2:`

`lcd.setCursor(0,1);`

`estado=3;`

`break;`

`case 3:`

`lcd.print();`

`estado=4;`

`break;`

`case 4:`

`lcd.setCursor(0,1);`

`estado=5;`

`break;`

`case 5:`

`lcd.print(Pot1);`

`estado=1;`

`break;`

`}`

`}`

`void MaqLED()`

`{`

`switch(estado)`

`{`

`case 1:`

`digitalWrite(7,HIGH);`

`estado=2;`

`ultimocambio=millis();`

`break;`

`case 2:`

`if (millis()))=ultimocambio+500)`

`{`

`estado=3;`

`}`

`break;`

`case 3:`

`digitalWrite(7,LOW);`

`estado=4;`

`ultimocambio= millis();`

`break;`

`case 4:`

`if (millis()))=ultimocambio+500)`

`{`

`estado=1;`

`}`

`break;`

`}`

`}`