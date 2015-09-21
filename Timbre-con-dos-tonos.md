# Timbre con dos tonos


## UNIVERSIDAD LATINA DE COSTA RICA - BACHILLERATO EN INGENIERÍA ELECTRÓNICA - MICROCONTROLADORES
### Mayron Jiménez  Sánchez

### Timbre con dos tonos, Introducción a Arduino

### Descripción del Sistema

El laboratorio consiste en la implementación de un arduino y un buzzer para produzcas dos diferentes tonos con  frecuencias distintas mediante el uso  de dos botones,  instalados en la protoboard , que al presionar el cualquiera de los dos,  el buzzer  emite un  sonido diferente.


### Listado de componentes requeridos
Para implementar el circuito timbre con dos tonos es necesario contar con:

1. Tarjeta ARDUINO UNO 
1. Cable USB para Arduino.
1. Tarjeta Protoboard.
1. Software IDE de Arduino.
1. buzzer.
1. Resistencia de 220 Ohms.
1. Push botton.


### Esquemático o diagrama del circuito
![](https://raw.githubusercontent.com/jorgerivera/ULCR-BINGE61/master/assets/Lab1c5.jpg)

### Código del programa

`int boton1=2;`

`int boton2=4;`

`int buzzer = 7;`

`int buttonState1 = 0;`

`int buttonState2 = 0;`
 
`void setup() {`

  `// put your setup code here, to run once:`

  `tone(7,3000,1000);`
	`pinMode(boton1, INPUT); `

	`pinMode(boton2, INPUT);`

	`pinMode(buzzer, OUTPUT);`
`}`
 
`void loop() {`
  `// put your main code here, to run repeatedly:`

  `buttonState1 = digitalRead(boton1);`

  `buttonState2 = digitalRead(boton2);`
 
  `if (buttonState1 == HIGH) { 	`
   	
	`tone(7,440,1000); `
  `}`
  `else if (buttonState2 == HIGH){`
	
	tone(7,1000,1000);
  }
 
 
}

### Descripción del programa realizado

Se inicia declarando los botones y en que pines se va a usar del Arduino, de igual manera se hace con el buzzer , se declaran dos botones  de estado para indicar que empiece en cero.
void setup : se declaran que los botones son entradas y el buzzer va hacer una salida.
void loop: es donde funciona el programa o corre,
Ahí se realiza  un if poniendo de condición que si se presiona el botón 1 realice los siguiente	tone(7,440,1000);  siendo esto que el número 7 representa el pin del buzzer, el número 440 es la frecuencia y el número 1000 es  el tiempo que dure encendió en milisegundos, para igual  manera el botón 2 funciona de la siguiente manera  tone(7,1000,1000);   siendo esto que el número 7 representa el pin del buzzer, el número 1000 es la frecuencia y el número 1000 es  el tiempo que dure encendió en  milisegundos.
