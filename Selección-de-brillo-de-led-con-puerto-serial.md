**UNIVERSIDAD LATINA DE COSTA RICA - BACHILLERATO EN INGENIERÍA ELECTRÓNICA - MICROCONTROLADORES**
**Leonardo Herrera Montoya**
**Selección de Brillo de led con puerto serial, Introducción a Arduino**

**Descripción del Circuito**

El sistema dispone primeramente de un led que cambiará la intensidad del brillo con cuatro casos distintos mediante el puerto serial del Arduino UNO. Se digitarán los 4 valores cada vez que se requiere cambiar el brillo mediante el Monitor Serial de Arduino IDE.

**Listado de Materiales**

1. Tarjeta Arduino UNO
2. Cables Jumper
3. Resistencia de 330 Ohm
4. Protoboard
5. Led


**Esquemático**

![]( https://raw.githubusercontent.com/jorgerivera/ULCR-BINGE61/master/assets/Lab1c10.jpg)

**Descripción del Programa**

_Código:_

`int ledPin = 5;

void setup() {

  Serial.begin(9600);

  pinMode(ledPin, OUTPUT);

}

void loop() {

  char incomingByte = Serial.read(); 
  switch (incomingByte) {

    case '0':

      analogWrite(ledPin, 0);

      break;

    case '1':

      analogWrite(ledPin, 75);

      break;

    case '2':

      analogWrite (ledPin, 150);

      break;

    case '3': 
 
      analogWrite(ledPin, 210);

      break;

    case '4': 

      analogWrite(ledPin, 255);

      break; 
 
  }
}`

Primeramente mediante **int ledPin = 5** se elige el pin 5 del Arduino con PWD, que es una técnica para obtener resultados analógicos con medios digitales.
En la función **setup** se inicia la comunicacióon serial con la sentencia Serial.begin(9600). Los 9600
indican la cantidad de baudios que va a manejar el puerto serie. Seguidamente con **pinMode(ledPin,**
**OUTPUT)** se coloca el pin 5 como salida.
Dentro de **loop** nos encontramos con la función **Serial.Read** el cual va a leer o capturar un byte desde el puerto serie y a su vez este va a devolver el siguiente byte desde el puerto serie, o  ́ -1 si no hay ninguno. Seguidamente usamos la sentencia **Switch** para que compare el valor de una variable con los valores especificados en las declaraciones de cada uno de los casos. Cuando se encuentra una sentencia
**case** cuyo valor coincide con la de la variable, se ejecuta el código en esa sentencia. Al final de cada **case** se coloca la palabra **Break** la cual se utiliza para que la sentencia **Switch** no continúe
ejecutando las siguientes expresiones. Finalmente se utiliza la función **AnalogWrite** para que determine el brillo del led, en un rango que va de 0 a 255. Donde 0 será el led apagado y 255 será el brillo máximo del
led.





