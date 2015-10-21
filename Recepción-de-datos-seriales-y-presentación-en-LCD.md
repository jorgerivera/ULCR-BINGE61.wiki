##### UNIVERSIDAD LATINA DE COSTA RICA - BACHILLERATO EN INGENIERÍA ELECTRÓNICA - MICROCONTROLADORES
##### Bryan Fallas León / Michael Fallas León / Carlos Coronel Redondo

##### Recepción de datos seriales y presentación en LCD
###### Descripción del Sistema
El sistema consiste en la implementación de un circuito capaz de llevar a cabo la recepción de un mensaje por medio del puerto serial y, a su vez, mostrarlo a través de una pantalla de cristal líquido. El sistema está basado en el uso de un microcontrolador, un Arduino en este caso, al cual se le define la configuración respectiva para dicha función mediante la programación del mismo utilizando el lenguaje C++. La programación del sistema se desarrolla utilizando el IDE de Arduino el cual, posteriormente, es cargado en la tarjeta controladora. Para el desarrollo del presente laboratorio, se utilizan diferentes componentes electrónicos (resistencias, diodos LED y potenciómetros) así como el uso de dos LCD. Se implementan dos sistemas independientes, pero con una programación que difiere una de la otra. Se cargará a una tarjeta una programación basada en máquinas de estado y a otra una programación sencilla sin el empleo de este concepto. Además, cada sistema contará con un diodo led de referencia el cual tendrá un parpadeo con un tiempo definido de 500 milisegundos para cambiar de encendido a apagado o viceversa; esto permitirá observar claramente el efecto de la implementación de la máquina de estados en el sistema. Se define y realiza la configuración necesaria de los pines respectivos para la conexión del LCD para ambos microcontroladores; así como el pin respectivo de salida para el LED. El potenciómetro utilizado cumple la función de regular el brillo de la pantalla de cristal líquido.

###### Listado de componentes requeridos
Para implementar el sistema capaz de transmitir mediante el puerto serial y mostrarlo en un LCD es necesario contar con:


1. Tarjeta ARDUINO UNO (o equivalente) (2).
1. Cable USB para Arduino (2).
1. Protoboard (2).
1. Software IDE de Arduino.
1. Diodo LED de cualquier color (2).
1. Resistencia de 220/330 Ohms (2).
1. Potenciómetro de 10 kOhms (2).
1. Pantalla de cristal líquido LCD (2).
1. Cables para conexión.


###### Esquemático o diagrama del circuito
El diagrama del sistema implementado se muestra a continuación:
![](https://raw.githubusercontent.com/jorgerivera/ULCR-BINGE61/master/assets/Lab2c4.png)

###### Descripción del programa realizado
En la primer código del programa que se presenta (sin máquina de estados), primeramente se incluye la librería para poder llevar a cabo el uso de la pantalla de cristal líquido:


Primeramente, se debe incluir la librería: LiquidCrystal.h.


Posteriormente, se da inicio a esta librería, en el cual se definen los pines a utilizar por la LCD (pines 2, 3, 4, 5, 11 y 12 en este caso); así como la definición del pin para el diodo LED de referencia (pin 9):

                    //Inicializar la librería con los números de los pines de la interface y definición del pin para el LED

                    LiquidCrystal lcd(12,11,5,4,3,2);
                    int pinLed = 9;

En el void setup() del programa, se ingresan aquellas acciones que solo se correrán una única vez en la ejecución de este; en este caso se añade el ajuste de la pantalla de cristal líquido, así como la velocidad definida para la comunicación serial y el pin conectado al LED como pin de salida:

                    void setup() {

                    // Ajustando el número de columnas y filas de la LCD

                    lcd.begin(16, 2);

                   // Inicializar la comunicación serial
 
                   Serial.begin(115200);

                  // Se define el pin conectado al LED como salida
 
                  pinMode(pinLed, OUTPUT);

                  }

Una vez hecho esto, se procede a escribir todas aquellas acciones que se estarán ejecutando constantemente al poner en funcionamiento el programa. Estas acciones se añaden en el void loop() entra las cuales se coloca como primera acción el parpadeo del diodo LED; en este caso se define un tiempo de espera (delay) de 500 milisegundos para que este se mantenga encendido y proceda a apagarse o el proceso inverso. Una vez concluida esta función, el sistema procede a verificar si hay datos en el puerto serial para ser transmitidos, si es así se procede a borrar la pantalla LCD, se leen todos los caracteres y, finalmente, se muestran en la pantalla en la pantalla de cristal líquido:

                 void loop() {
       
                 //Proceso de parpadeo del LED

                 digitalWrite(pinLed, HIGH);

                 delay(500);

                 digitalWrite(pinLed, LOW);

                 delay(500);

                // Cuando los caractéres llegan al puerto serial

                if (Serial.available()) {

                // Borrar la pantalla

                lcd.clear();

                // Leer todos los caractéres disponibles

                while (Serial.available() > 0) {

                // Mostrar el mensaje LCD

                lcd.write(Serial.read());

                }

               }

              }

En el segundo código en la cual se lleva a cabo la programación por medio de máquinas de estado se ingresa primeramente la librería para poder hacer uso de la pantalla de cristal líquido LCD:


Primeramente se debe incluir la librería LiquidCrystal.h para hacer uso del LCD.


Una vez realizado esto, se procede a inicializar la librería definiendo los pines para el uso del LCD, de la cual se definen los pines 2, 3, 4, 5, 11 y 12 en este caso en particular; así como el pin 9 para el uso del LED de referencia. Además, a diferencia de la programación anterior, se añaden tres variables (estadoLed, estadoMaq y ultimoCambio) que servirán para emplear las máquinas de estados:


                  // Inicializar la librería con los números de los pines de la interface, definición del pin para el LED y variables para las máquinas de estado

                  LiquidCrystal lcd(12,11,5,4,3,2);

                  int pinLed = 9;

                  int estadoLed;

                  int estadoMaq;

                  unsigned long ultimoCambio;


Posteriormente se ingresan, en el void setup(), aquellas acciones a ejecutar una única vez. En este caso se da el ajuste de filas y columnas del LCD; así como la velocidad de comunicación en el puerto serial (115200 en este caso), y el pin conectado al LED se define como pin de salida. Adicional a esto, se define como estado inicial el estado 1 para ambas máquinas de estado:


                  void setup() {

                 // Ajustando el número de columnas y filas de la LCD

                 lcd.begin(16, 2);

                 // Inicializar la comunicación serial

                 Serial.begin(115200);

                 // Se define el pin conectado al LED como salida

                 pinMode(pinLed,OUTPUT);

                 // Se definen las variables para las máquinas de estado

                 estadoLed=1;

                 estadoMaq=1;

                 }


Luego, en el void loop(), se añade la ejecución de ambas máquinas de estado como un proceso constante:


                 void loop() {

                 // Inicializar las máquinas de estado

                 maqLed();

                 maqSerialLCD();

                 }


En la máquina de estados para el LED se definen cuatro estados. En el primer estado se pone en alto el pin conectado al LED de referencia y automáticamente se procede a cambiar al segundo estado. Además, se le da un valor a la variable ultimoCambio igual a la cantidad de milisegundos transcurridos desde que se ejecutó el programa. En el segundo estado, se da el tiempo de espera para el cambio de estado en el LED (apagarlo); aquí se da una condición la cual define un tiempo total de 500 milisegundos, una vez transcurrido este tiempo se pasa automáticamente al tercer estado. En el tercer estado, el pin conectado al diodo LED se pone en bajo, por lo que el LED se apaga. Además se le da un valor a la variable ultimoCambio igual al tiempo en milisegundos transcurrido desde que se inicia el sistema. Se pasa automáticamente al cuarto estado. En este último estado se procede a dar un tiempo de espera de 500 milisegundos mediante una condición que involucra la variable ultimoCambio. Pasado este tiempo se pasa al estado uno. A continuación se presenta la programación de la máquina de estados del LED:


                 // Máquina de estado para el LED

                 void maqLed() {

                 switch(estadoLed){

                 case 1:

                 digitalWrite(pinLed,HIGH);

                 estadoLed=2;

                 ultimoCambio=millis();

                 break;

                 case 2:

                 if(millis()>=ultimoCambio+500) {

                 estadoLed=3;

                 }

                 break;

                 case 3:

                 digitalWrite(pinLed,LOW);

                 estadoLed=4;

                 ultimoCambio=millis();

                 break;

                 case 4:

                 if(millis()>=ultimoCambio+500) {

                 estadoLed=1;

                 }

                 break;

                }

               }


En la máquina de estados para realizar el proceso de comunicación serial y mostrar los datos en el LCD se definen tres estados. En el primer estado, el sistema verifica únicamente si hay datos por transmitir en el puerto serial. Si hay datos por transmitir, pasa al estado dos. En el segundo estado, se procede a borrar la pantalla de cristal líquido, y automáticamente pasa al tercer estado. En este último estado, se procede a escribir en el LCD lo leído en el puerto serial y pasa automáticamente en el estado 1. A continuación se muestra la programación de esta máquina de estados:


                // Máquina de estado para el proceso de transmisión serial y LCD

                void maqSerialLCD() {
 
                switch (estadoMaq) {

                case 1:

                if (Serial.available()) {

                estadoMaq=2;

                }

                break;

                case 2:

                lcd.clear();

                estadoMaq=3;

                break;

                case 3:

                if (Serial.available() > 0) {

                lcd.write(Serial.read());

                }

                else {

                estadoMaq=1;

                }

                break;  

                }

               }