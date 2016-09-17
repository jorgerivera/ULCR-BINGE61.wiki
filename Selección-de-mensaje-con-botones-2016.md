#  Selección de mensaje con botones

El objetivo de este proyecto es  programar un arduino y conectarlo de forma tal que  tuviéramos dos botones de selección.
En caso de tener ambos botones sin presionar el arduino debía escribir el mensaje “ningun botón”,  si se presionaba el botón uno, el mensaje debería ser “botón 1”, de presionar el botón 2 el mensaje debía ser “botón 2”, y en caso de presionar ambos  el mensaje debía ser “Ambos botones”.

##  Descripción del circuito
Como circuito en físico únicamente requerimos conectar dos botones pulsadores a los pines del arduino 0 y 1.
Para esto conectamos un pin de cada botón directamente al pin que entrega 5V del arduino. Y en el otro pin de cada uno de los botones ponemos un cable hasta el pin A0 y A1 del arduino respectivamente, y una resistencia de 1 K a tierra del arduino, así, según nuestra configuración la entrada del arduino estará en cero a menos que se pulse el botón, caso en el que pasara a 5V.

## Materiales requeridos

   1-           Arduino Uno

   2-         Botones pulsadores N.O

   2-          Resistencia 1KΩ

## Esquemático del circuito

![](http://i133.photobucket.com/albums/q41/luism2000/VD/Proyectos/Esquematico.jpg)

## Código Arduino
Se utilizo el siguiente codigo:


`int Pin1 = 0;`
`int Pin2 = 0;`

`void setup() {`
  `Serial.begin(9600);`
  `pinMode(A0, INPUT);`
  `pinMode(A1, INPUT);`
`}`

`void loop() {`
  `Pin1=digitalRead(A0);`
  `Pin2=digitalRead(A1);`

    `if (Pin1 == HIGH) {`
      `if(Pin2 == HIGH){`
        `Serial.println("ambos botones");`
        `}`
        `else{`
      `Serial.println("Boton 1"); }}`
  `else if(Pin2 == HIGH){`
      `Serial.println("Boton2");`
  `}`
      `else{`
       `Serial.println("Ninguno presionado");`
  `}`
 
  `delay(100);`
`}`


## Descripción del código

### Iniciamos el código definiendo las dos variables cuyos valores vamos a medir 

int Pin1 = 0;

int Pin2 = 0;

###  Definimos los pines A0 y A1 como entradas
  pinMode(A0, INPUT);
  pinMode(A1, INPUT);

### Relacionamos los valores de Pin 1 y Pin 2 con los valores existentes en los pines A0 y A1 respectivamente.
  Pin1=digitalRead(A0);
  Pin2=digitalRead(A1);

### Establecemos un condicional de forma que:

    if (Pin1 == HIGH) {                En caso que el Pin1 esté en alto
      if(Pin2 == HIGH){                 Si el Pin2 está en alto, entones ambos están en alto
        Serial.println("ambos botones");
        }pin!”
        else{                           Si Pin2 está en bajo el valor deberá ser “Boton 1”
      Serial.println("Boton 1");
  }
  }
  else if(Pin2 == HIGH){                 Ahora si Pin1 esta en bajo y el dos en alto, la salida deberá ser “Boton2” 


      Serial.println("Boton2");
  }
      else{  Serial.println("Ninguno presionado");                     Si Pin2 en bajo entonces no se está presionando ningún Botón
      



## Resultados obtenidos


Se logró obtener los mensajes deseados, con el comportamiento esperado según la selección de botones que se realizara, aunque a  pesar de realizar la conexión de los botones de forma tal que estuvieran conectados a tierra mediante una resistencia para tener siempre una referencia de voltaje clara sobre el pin escogido, se obtuvo bastante variaciones respecto al valor que deseábamos que leyera el pin, esto se dio principalmente por las características físicas de los botones disponibles en el laboratorio, los cuales no siempre realizaban el contacto en el momento deseado, además de que producían un “rebote” de señal muy grande, lo que distorsionaba el valor leído por el pin.

