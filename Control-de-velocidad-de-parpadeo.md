##### UNIVERSIDAD LATINA DE COSTA RICA - BACHILLERATO EN INGENIERÍA ELECTRÓNICA - MICROCONTROLADORES
##### Bryan Fallas León

##### Velocidad de parpadeo, Introducción a Arduino
###### Descripción del Sistema
El sistema consiste en la implementación de un circuito que sea capaz de controlar la velocidad con que parpadea un LED al ajustar un potenciómetro de manera manual. El sistema está basado en el uso de un microcontrolador, para el cual se emplea por medio de la tarjeta de Arduino, al cual se le define la configuración respectiva para que lleve a cabo dicha función mediante la programación de este utilizando el lenguaje C++. La programación del sistema es desarrollado por medio del IDE de Arduino para, posteriormente, ser cargada en la tarjeta controladora. En el sistema se utilizan dos componentes electrónicos (LED y potenciómetro), los cuales, cada componente es asignado al pin correspondiente del Arduino previamente definido. La conexión física de estos componentes y el pin asignado se realiza por medio del cableado entre estos. Una vez definido los pines, se realiza la configuración necesaria para que el pin, al cual esté conectado el potenciómetro, funcione como pin de entrada; este pin será analógico, de modo que permita la lectura del valor analógico presente al variar el valor resistivo del potenciómetro. Posteriormente, este valor es guardado en una variable asignada en la programación que definirá un tiempo de espera (delay) en el Arduino; del cual el pin de salida asignado al LED esperará el tiempo correspondiente al delay para encender o apagar el LED. En otras palabras, el valor analógico tomado del potenciómetro definirá el tiempo  de delay del Arduino (detención del programa) y, de este modo, permitir el control de la velocidad de parpadeo del LED.

###### Listado de componentes requeridos
Para implementar el circuito controlador del brillo de un LED con un potenciómetro es necesario contar con:

1. Tarjeta ARDUINO UNO (o equivalente).
1. Cable USB para Arduino.
1. Tabla de montaje (Protoboard).
1. Software IDE de Arduino.
1. Diodo LED de cualquier color.
1. Resistencia de 220/330 Ohms.
1. Potenciómetro de 10 kOhms.

###### Esquemático o diagrama del circuito
El diagrama del circuito implementado se muestra a continuación:

![]( https://raw.githubusercontent.com/jorgerivera/ULCR-BINGE61/master/assets/Lab1c1.png)
###### Código del programa
int pinPot = A0;

int pinLed = 9;

int valorPot;

int parpadeo;

void setup() {

pinMode(pinLed, OUTPUT);

}

void loop() {

valorPot = analogRead(pinPot);

parpadeo = map(valorPot, 0, 1023, 0, 500);

digitalWrite(pinLed, HIGH);

delay(parpadeo);

digitalWrite(pinLed, LOW);

delay(parpadeo);

}

###### Descripción del programa realizado
En la primera sección del código del programa del sistema realizado:	

	// Se define el pin A0 como entrada

	para el potenciómetro.

	int pinPot = A0;

	// Se define el pin 9 para el LED.

	int pinLed = 9;

	// Se define la variable para elvalor del potenciómetro.

	int valorPot;

	// Se define la variable para la función map.

	int parpadeo;
	
se declaran los pines a utilizar de la tarjeta de Arduino, así como las diferentes variables que se emplearán para el funcionamiento del mismo. En este caso, se utilizan únicamente dos pines del microcontrolador: un pin analógico asignado al potenciómetro (A0) y un pin PWM asignado al LED (9). Cabe destacar que es posible la utilización de otros pines del Arduino siempre que cumplan con la característica requerida para dicha función (un pin analógico y un pin PWM). Además se declaran dos variables: ''valorPot'' que será la variable que tomará el valor analógico medido del potenciómetro y ''parpadeo'' la cual será utilizada para escalar el valor leído en la variable anterior a un valor adecuado para la salida.
	 
Posteriormente, en la siguiente sección del código:

	 void setup() {

	 	// Se declara el pin del LED como salida:

	 	pinMode(pinLed, OUTPUT);

	 }

se define el pin del Arduino a la cual está conectado el diodo LED como un pin de salida. Esto se realiza en el void setup() dado que esta acción solo debe de ser ejecutada una única vez durante la ejecución del programa.
	
Y, finalmente, en la última sección del código del programa:
	
	void loop() {

	// Leemos el valor del potenciómetro y lo almacenamos:

	valorPot = analogRead(pinPot);

	// Se establecen los límites de los valores:

	parpadeo = map(valorPot, 0, 1023, 0, 500);

	// Se enciende el LED:

	digitalWrite(pinLed, HIGH);

	// Se detiene el programa durante <valorPot> milisegundos:

	delay(parpadeo);

	// Se apaga el LED:

	digitalWrite(pinLed, LOW);

	// Se detiene el programa durante <valorPot> milisegundos:

	delay(parpadeo);

	}
	
se incluyen en el void loop() todas aquellas acciones que se estarán llevando a cabo constantemente mientras se dé la ejecución del programa. Primeramente se guarda en la variable ''valorPot'' el valor analógico leído del pin conectado al potenciómetro por medio de la función analogRead(). Posterior a ello, se le asigna a la variable ''parpadeo'' un valor escalado del valor de la variable ''valorPot'' mediante la función map(). Una vez definidos los valores que tomarán cada variable, se procede a encender el diodo LED al poner en alto la salida del pin conectado a este mediante la función digitalWrite(). Una vez encendido el LED, se da un tiempo de espera en el cual se detiene el programa de acuerdo al valor analógico presente en la variable ''parpadeo'' en milisegundos, por medio de la función delay(). Una vez acabado el tiempo de espera, se procede a apagar el diodo LED utilizando de nuevo la función digitalWrite(). Y, finalmente, se procede a realizar otro tiempo de espera de acuerdo a la variable ''parpadeo'' utilizando nuevamente la función delay(). Esto se estará ejecutando constantemente.