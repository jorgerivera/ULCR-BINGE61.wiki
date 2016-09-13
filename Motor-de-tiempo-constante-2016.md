**UNIVERSIDAD LATINA DE COSTA RICA - BACHILLERATO EN INGENIERÍA ELECTRÓNICA - MICROCONTROLADORES**

**Elizabeth Rodríguez Chacón**

**Motor DC de tiempo constante, Introducción a Arduino**

## Descripción del  sistema
El sistema consiste en la elaboración de un programa capaz de hacer que un motor gire un determinado tiempo mediante la pulsación de un push botton. Para los fines de este curso se realizará mediante la utilización de la plataforma Arduino además de una etapa de amplificación, debido a que el Arduino no le proporciona al motor la corriente necesaria para poder funcionar de manera adecuada.

## Listado de componentes requeridos
1. Tarjeta Arduino UNO (o equivalente).
2. Cable USB para Arduino.
3. Software IDE de Arduino.
4. Motor DC 5V 
5. Push Botton
6. Resistencias de 1KOhm (2), 10kOhms
7. Transistor 2N2222
8. Relay de 5V
9. Diodo de silicio

## Diagrama del circuito
Falta adjuntar imagen

## Código del programa
```
  void setup() {
  pinMode(8,INPUT);
  pinMode(12,OUTPUT);
  digitalWrite(12,LOW);
}
 
 void loop() {
 int M= digitalRead(8);
 if(M==LOW){
   digitalWrite(12,HIGH);
   delay(2000);
   digitalWrite(12,LOW);
 } 
}
```
## Descripción del código

Falta adjuntar imagen

