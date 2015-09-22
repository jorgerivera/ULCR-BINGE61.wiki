# DESCRIPCION DEL CIRCUITO
El siguiente circuito es para el control de un servomotor por medio de tarjetas controladoras Arduino, las cuales están programadas para el control de la entradas y salidas (Pines) presentes en la tarjeta. Por medio de la programación de variables se controla un potenciómetro y la lectura de la variables de posición que van desde los 0 a los 180 grados.

# LISTADO DE MATERIALES
Para esta practica se necesitaran los siguientes
materiales.
Cant. Material
1 Arduino
1 Protoboard
1 potenciómetros
1 motores (DC, servo)
5 Cables

# DIAGRAMA DEL CIRCUITO
En la siguiente figura se detalla el diagrama del circuito construido, se utiliza una tarjeta Arduino como integración del servomotor con la parte de manejo del control de posición angular.


A nivel general el servomotor tienen tres cables:energía, la tierra y de señal. El cable de alimentación es típicamente rojo, y debe ser conectado al pin 5V de la placa Arduino. El cable de tierra suele ser negro y debe estar conectado a un conector de tierra en el tablero y a la tierra del protoboard. El control de señal es normalmente de color amarillo y se debe conectar al pin 3 de la placa Arduino.

El potenciómetro debe ser conectado de manera que sus dos pines exteriores están conectados al poder (+ 5V) y a tierra, y su pin central esta conectado a la entrada analógica A0 en el Arduino.

Descripción del programa realizado

A continuación se detalla el código utilizado para la programación del Arduino para la programación del control de posición del servomotor:

include <Servo.h>
Servo myservo;
int potpin = A0;
int val;
void setup() 
{
  // put your setup code here, to run once:
myservo.attach(3);
}

void loop() {
  // put your main code here, to run repeatedly: 
  val = analogRead(potpin);            
  val = map(val, 0, 1023, 0, 180);     
  myservo.write(val);                  
  delay(5);
}

Lo primero que se declara en el código son las variables de control (potpin,val). La variable “potpin” controla la lectura que se da en el potenciómetro, la variable “val” es la que toma el valor del pin análogo para darnos la posición entre 0 y 180 grados. Luego estos datos son procesados y escritos al servo para que se desplace a la posición solicitada.
