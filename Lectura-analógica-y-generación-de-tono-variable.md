# Universidad Latina de Costa Rica

# Bachillerato en Ingeniería Electrónica

# Microcontroladores
***

## Jennifer Vargas Badilla
## Leonardo Herrera Montoya
***


## Lectura analógica y generación de tono variable.

### I. DESCRIPCIÓN DEL CIRCUITO

Esta práctica cumple con las siguientes 

especificaciones:

Se lee el valor de un potenciómetro utilizando el

convertidor Analógico a Digital y se reproduce un

tono con una frecuencia que sea proporcional al

valor leído.

### II. LISTADO DE MATERIALES

1. 1 Arduino
2. 1 Protoboard
3. 1 Buzzer
4. 1 Potenciómetro
5. 1 LED
6. 1 Resistencia 330 ohms

### III. ESQUEMÁTICO DEL CIRCUITO

![](http://fotos.subefotos.com/25355588dfe9c32f7dc16f93a18db4eeo.jpg)

### IV. DESCRIPCIÓN DEL PROGRAMA

**1. Sin máquina de estados:**

Se declaran las variables y pines a usar.

Se asignan como entradas o salidas.


> `int led = 13; // Pin del Led`

> `int buzzer=8; // Pin del buzzer`

> `int pot=A1; // Pin de potenciómetro`

> `int duracion=250; // Tiempo del tono en ms`

> `void setup() {`

> `pinMode(led, OUTPUT); // Pin 13 salida digital`

> `pinMode(buzzer,OUTPUT); // Pin 8 salida digital`

> `pinMode(pot,INPUT); // Pin A1 entrada analógica`

> `}`

Se tiene como adicional el parpadeo de un LED.

> `void loop() {`

> `digitalWrite(led, HIGH); // Enciende el Led`

> `delay(500); // Pausa de 500 ms`

> `digitalWrite(led, LOW); // Apaga el Led`

> `delay(500);`

En la variable tono almacenamos el valor leído

del potenciómetro, hacemos un escalado de

la frecuencia por medio de la función MAP ( ),

seguidamente con la función TONE ( ) se reproduce

el sonido y se le agrega un DELAY para que el

tono no vaya tan rápido y se escuche más limpio.

> `int tono=analogRead(pot);`

> `// Variable donde se almacena el valor del pot`

> `int frecuencia= map(tono,0,1023,100,5000);`

> `//escalado de la frecuencia de 100 a 5000Hz`

> `//Función tone() que recibe:`

> `// 1ra posición: Pin del elemento sonoro`

> `// 2da posición: Frecuencia en Hz`

> `// 3ra posición: Duración del tono`

> `tone(buzzer, frecuencia, duración);`

> `delay(200); // se agrega para que no vaya`

> `tan rápido y quede mas limpio`

> `}`


