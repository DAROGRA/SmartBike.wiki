Welcome to the SmartBike wiki!

Integrantes
* Giselle Alejandra Mojica Rodriguez
* Carlos Julian Furnieles Chipagra
* Daniel Andres Rojas Granados
* Johan Elias Quiroga Quintero





# Presentation
[Presentation Proyecto SmartBike](https://docs.google.com/presentation/d/1Wavdeji-YGPG9GkNzC1Mdx-_66zhet7SxvWXSMgJCLU/edit?usp=sharing)
![Screenshot](/Graficos/Logo.jpg)

## Descripción de la problemática

La bicicleta es considerada un transporte eficiente y amigable con el medio ambiente, debido a esto en ciudades como Bogotá se ha convertido en el medio de transporte principal para muchas personas, llamando la atención tanto de criminales que buscan aprovecharse del amplio mercado, como de las empresas que buscan brindar soluciones en seguridad y comodidad. Sin embargo, las soluciones mencionadas anteriormente suelen ser costosas, además de estar integradas de forma forzada con un modelo de bicicleta en específicas, por ello el proyecto SmartBike busca brindar una alternativa económica para los usuarios de bicicleta, permitiendo les otorgar a una bicicleta normal las caracteríscas de una inteligente. 


## Objetivos
### General
Desarrollar un sistema portable que permita optimizar la experiencia de los usuarios y pueda ser utilizado en cualquier tipo de bicicleta.
### Específicos
1. Diseñar un sistema integrando múltiples módulos de desarrollo basado en el microcontrolador SoC ESP32.
2. Crear un prototipo en PCB reproducible, que integre todo el sistema.
3. Realizar pruebas del prototipo diseñado.
## Requerimientos funcionales
Entre los requerimientos funcionales del sistema se encuentran:

- Sistema de alimentación de bajo consumo, que asegure una buena autonomía con baterías.
- Uso de un sistema operativo de tiempo real para el funcionamiento del dispositivo.
- Montaje del dispositivo en un circuito impreso.
- Comunicación de la placa con los distintos periféricos mediante protcolos de comunicación estándar.

## Requerimientos no funcionales





## Diagrama de bloques 

![]( https://github.com/DAROGRA/SmartBike/blob/main/Screenshot_2.png?raw=true)

## Diagrama de flujo

## Componentes a usar
## Datasheets
## Consumos de Corriente
## Diseño de PCB
### sección de alimentación
### Seccion Luces Delanteras
### Seccion Luces Traseras
### Seccion UART-USB
### Seccion LDR
### Seccion Acondicionamiento ESP
### Seccion Conectores Sensores
## Ruteo y consideraciones
## Pedido Placa
## Soldadura
## Prueba de sensores con Arduino y ESP32
Para comprobar el funcionamiento apropiado de los componentes se implementó un código sencillo en arduino para el módulo RFID, SIM800L y GPS.
### RFID
En primer lugar se llevó a cabo la obtención del ID correspondiente al módulo RC522 que se adquirió, para ello se implemento el siguiente código:
```
#include <SPI.h>
#include <MFRC522.h>

#define RST_PIN  9    //Pin 9 para el reset del RC522
#define SS_PIN  10   //Pin 10 para el SS (SDA) del RC522
MFRC522 mfrc522(SS_PIN, RST_PIN); //Creamos el objeto para el RC522

void setup() {
  Serial.begin(9600); //Iniciamos la comunicación  serial
  SPI.begin();        //Iniciamos el Bus SPI
  mfrc522.PCD_Init(); // Iniciamos  el MFRC522
  Serial.println("Lectura del UID");
}

void loop() {
  // Revisamos si hay nuevas tarjetas  presentes
  if ( mfrc522.PICC_IsNewCardPresent()) 
        {  
      //Seleccionamos una tarjeta
            if ( mfrc522.PICC_ReadCardSerial()) 
            {
                  // Enviamos serialemente su UID
                  Serial.print("Card UID:");
                  for (byte i = 0; i < mfrc522.uid.size; i++) {
                          Serial.print(mfrc522.uid.uidByte[i] < 0x10 ? " 0" : " ");
                          Serial.print(mfrc522.uid.uidByte[i], HEX);   
                  } 
                  Serial.println();
                  // Terminamos la lectura de la tarjeta  actual
                  mfrc522.PICC_HaltA();         
            }      
  } 
}
```
Una vez se conoce el ID correspondiente, se configura de modo que sólo se considere como "Acceso concedido" cuando el ID recibido coincide con el ID identificado anteriormente:
```
#include <SPI.h>
#include <MFRC522.h>

#define RST_PIN  9    //Pin 9 para el reset del RC522
#define SS_PIN  10   //Pin 10 para el SS (SDA) del RC522
MFRC522 mfrc522(SS_PIN, RST_PIN); ///Creamos el objeto para el RC522

int ledPIN = 6;

void setup() {
  Serial.begin(9600); //Iniciamos La comunicacion serial
  SPI.begin();        //Iniciamos el Bus SPI
  mfrc522.PCD_Init(); // Iniciamos el MFRC522
  Serial.println("Control de acceso:");
    pinMode(ledPIN , OUTPUT);  //definir pin como salida
}

byte ActualUID[4]; //almacenará el código del Tag leído
byte Usuario1[4]= {0x02, 0xD4, 0x3D, 0x1B} ; //código del usuario 1
void loop() {
  // Revisamos si hay nuevas tarjetas  presentes
  if ( mfrc522.PICC_IsNewCardPresent()) 
        {  
      //Seleccionamos una tarjeta
            if ( mfrc522.PICC_ReadCardSerial()) 
            {
                  // Enviamos serialemente su UID
                  Serial.print(F("Card UID:"));
                  for (byte i = 0; i < mfrc522.uid.size; i++) {
                          Serial.print(mfrc522.uid.uidByte[i] < 0x10 ? " 0" : " ");
                          Serial.print(mfrc522.uid.uidByte[i], HEX);   
                          ActualUID[i]=mfrc522.uid.uidByte[i];          
                  } 
                  Serial.print("     ");                 
                  //comparamos los UID para determinar si es uno de nuestros usuarios  
                  if(compareArray(ActualUID,Usuario1)){
                    Serial.println("Acceso concedido...");
                      digitalWrite(ledPIN , HIGH);   // poner el Pin en HIGH
                  }
                  else{
                    Serial.println("Acceso denegado...");
                    digitalWrite(ledPIN , LOW);   // poner el Pin en HIGH

                  }
                  
                  // Terminamos la lectura de la tarjeta tarjeta  actual
                  mfrc522.PICC_HaltA();
          
            }
      
  }
  
}

//Función para comparar dos vectores
 boolean compareArray(byte array1[],byte array2[])
{
  if(array1[0] != array2[0])return(false);
  if(array1[1] != array2[1])return(false);
  if(array1[2] != array2[2])return(false);
  if(array1[3] != array2[3])return(false);
  return(true);
}
```
## Prueba de componentes en la placa
## Diseños 3D
## Montaje
## Brochure
## Problemas
## Recomendaciones 
# NO USAR RIOT PARA UART