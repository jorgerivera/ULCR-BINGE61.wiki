# Universidad Latina de Costa Rica - Bachillerato en Ingeniería Electrónica - Microcontroladores.

## Sergio Alfaro Espósito.

## Lectura ADC por puerto serial, Introducción a Arduino.

## Descripción del circuito.

El circuito realizará la función de leer una entrada analógica conectada a un potenciómetro y mostrar el valor leído. El sistema lo que hará es leer el voltaje que hay en el potenciómetro (entre la patilla conectada a los 5V y la patilla central), este valor varía entre los 0V y 5V y cambia dependiendo del valor de resistencia que se ajuste en el potenciómetro. Posteriormente la tarjeta Arduino se encargará de convertir ese valor analógico a digital usando un convertidor interno, el cual se encarga de leer el voltaje para devolver un número en una escala entre 0 y 1023 (donde 0 corresponde a 0V y 1023 a 5V) y mostrarlo en la computadora.

## Lista de materiales.

1.	TARJETA ARDUINO UNO.
2.	PROTOBOARD.
3.	POTENCIÓMETRO 5KΩ.
4.	CABLES JUMPER Y USB.

## Esquemático.

![](https://raw.githubusercontent.com/jorgerivera/ULCR-BINGE61/master/assets/Lab1c7.png)

## Descripción del programa.

El código utilizado se muestra a continuación:

`void setup() {`

  `Serial.begin(9600);`
  `// inicializa la comunicación serial en 9600 bits por                                                         segundo`

`}`

`void loop() {`

  `int valor_sensor = analogRead(A0);`
  `// lee la entrada analógica desde el pin 0`

  `Serial.println(valor_sensor);`
  `// muestra el valor leído`

  `delay(1);     `
  `// retraso entre lectura y lectura, para la estabilidad`

`}`

Lo primero es iniciar la comunicación serial en la función setup, a 9600 bits por segundo, entre la tarjeta Arduino y la computadora. 

   `void setup() {`

     `Serial.begin(9600);`

Posteriormente, en el loop principal, se debe declarar una variable responsable del almacenamiento del valor de resistencia (entre 0 y 1023) del potenciómetro. Este valor proviene de la lectura del pin de entrada analógica A0.

   `void loop() {`

      `int valor_sensor = analogRead(A0);`

Finalmente este valor se debe mostrar por medio de una herramienta proporcionada por el software IDE de Arduino, llamada monitor serial, que permite enviar y visualizar los datos que se manejan a través del puerto serial.

`   Serial.println(valor_sensor);`

En el código se agregó una línea de retraso entre las lecturas para mayor estabilidad.

`   delay(1);     `