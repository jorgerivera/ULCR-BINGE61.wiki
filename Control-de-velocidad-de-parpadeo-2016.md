En la siguiente práctica se implementará un circuito el cual será capaz de controlar la velocidad de parpadeo de un LED mediante el ajuste manual de un potenciometro. El circuito se implementará mediante un microcontrolador Arduino UNO y dos componentes electrónicos los cuales serán un potenciometro y un LED. Se programará el microcontrolador mediante un programa diseñado en el IDE de Arduino, al cual se le definirán sus correspondientes entradas y salidas, la entrada será dada por un el potenciomentro, al cual se le asignará un valor de 0v a 5v, este valor se introducirá en un pin analógico del arduino, el cual mediante este valor, definirá una función de mapeo que indicará la velocidad de parpadeo del led, entre mayor sea la entrada análoga, mayor será la demora de parpadeo del LED, el sistema contará con una unica salida digital en donde se conectará la luz LED.

**Listado de componentes:**
- Microcontrolador Arduino UNO
- Cable USB para el Arduino
- Una protoboard
- Software IDE de Arduino
- Un diodo LED
- Una resistencia de 330 Ohms.
- Un potenciómetro de 10 kOhms.

**Diagrama del circuito:**

![My Unicorn](https://raw.githubusercontent.com/jorgerivera/ULCR-BINGE61/master/assets/Lab1c1.png)

**Código del programa para Arduino IDE:**

    int pinPot = A0;  // pin en donde se usará el potenciómetro

    int pinLed = 9;  // pin en donde se utilizará el diodo LED

    int valorPot;  // Variable para el valor del potenciómetro

    int parpadeo;  // Función del map

    void setup() { // aquí se pondrá el código que solo se correrá una vez al iniciar el programa:
      
  
      pinMode(pinLed, OUTPUT);  // Se indica que el pin asignado como pinLed, será un pin de salida.
  
    }

    void loop() {  // aqui se pondra el código loop que se correrá repetidamente: 
      
  
    valorPot = analogRead(pinPot); // Lee el valor del pot y lo guarda en la variable valorPot

    parpadeo = map(valorPot, 0, 1023, 100, 500);  // función de mapeo que definirá el delay

    digitalWrite(pinLed, HIGH); // Función que encenderá el diodo LED

      delay(parpadeo);

    digitalWrite(pinLed, LOW);  // Función que apagará el diodo LED

      delay(parpadeo);

    }

La función de delay será el encargado de decidir cada cuanto se encenderá o se apagará el diodo LED mediante la función de parpadeo, dependiendo del valor analógico que posea el potenciómetro. Este valor analógico será usado por la función map, la cual utilizando un rango de 0 a 1023, guardará el valor en la función definida como parpadeo para definir que tan rápido se encenderá o se apagará el diodo LED.