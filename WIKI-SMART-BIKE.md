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
###RFID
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
## Prueba de componentes en la placa
## Diseños 3D
## Montaje
## Brochure
## Problemas
## Recomendaciones 
# NO USAR RIOT PARA UART