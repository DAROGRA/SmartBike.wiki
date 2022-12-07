Welcome to the SmartBike wiki!

Integrantes
* Giselle Alejandra Mojica Rodriguez
* Carlos Julian Furnieles Chipagra
* Daniel Andres Rojas Granados
* Johan Elias Quiroga Quintero





# Presentación

![image](https://user-images.githubusercontent.com/60418323/206137256-6f54b570-bdcd-4455-b757-5689dc826fdd.png)


[Presentation Proyecto SmartBike](https://docs.google.com/presentation/d/1Wavdeji-YGPG9GkNzC1Mdx-_66zhet7SxvWXSMgJCLU/edit?usp=sharing)


## Descripción de la problemática

La bicicleta es considerada un transporte eficiente y amigable con el medio ambiente, debido a esto en ciudades como Bogotá se ha convertido en el medio de transporte principal para muchas personas, llamando la atención tanto de criminales que buscan aprovecharse del amplio mercado, como de las empresas que buscan brindar soluciones en seguridad y comodidad. Sin embargo, las soluciones mencionadas anteriormente suelen ser costosas, además de estar integradas de forma forzada con un modelo de bicicleta en específicas, por ello el proyecto SmartBike busca brindar una alternativa económica para los usuarios de bicicleta, permitiendoles otorgar a una bicicleta normal las caracteríscas de una inteligente. 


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
Los requerimientos no funcionales del sistema comprenden:
- Interfaz amigable con el usuario, de fácil comprensión y capaz de optimizar su experiencia en trayectos en bicicleta.
- Implementar un modelo físico que evidencie el funcionamiento adecuado del sistema embebido.


## Diagrama de bloques 
![image](https://user-images.githubusercontent.com/60418323/206125311-be6466a4-2bf1-49e7-b009-8d5529135d44.png)


## Diagrama de flujo
![image](https://user-images.githubusercontent.com/60418323/206125215-e9e7fcd5-a23b-48d7-bc83-af0f8edd1d11.png)


## Componentes a usar
- ESP32 wrover b.
- SIM800L.
- GPS NEO 6M v2.
- RFID RC522.
- Sensor LDR.
- Sensor proximidad GP2YOA21YKOF.
- Pantalla I2C 128x64.
- LED de potencia.
- Tira LED.
## Datasheets
Lograt unaintdatasheet de cada componente se encuenctran al seguir el [vínculo](https://github.com/DAROGRA/SmartBike/tree/main/Datasheets).
| Sensor/Modulo       | Nombre              | Datasheet                                                                                     |
|---------------------|---------------------|-----------------------------------------------------------------------------------------------|
| Modulo GPS          | NEO-6M v2           | https://www.tme.eu/Document/274aa97d7454f2dc99f0a8e6148999f0/NEO-6_DataSheet.pdf              |
| Modulo RFID         | RC522               | http://www.handsontec.com/dataspecs/RC522.pdf                                                 |
| Sensor distancia IR | INFRARROJO   SHARP  | https://global.sharp/products/device/lineup/data/pdf/datasheet/gp2y0a21yk_e.pdf               |
| MÓDULO SENSOR LDR   | MÓDULO   SENSOR LDR | https://naylampmechatronics.com/sensores-luz-y-sonido/135-modulo-sensor-ldr.html              |
| Modulo Sim          | Sim800l             | https://lastminuteengineers.com/sim800l-gsm-module-arduino-tutorial/                          |
| ESP32               | ESP32­-WROVER­-B    | https://www.espressif.com/sites/default/files/documentation/esp32-wrover-b_datasheet_en.pdf   |
| OLED                | 128 x   64 Graphic  | https://www.vishay.com/docs/37329/37329.pdf                                                   |
| Luces               | Luces               |
## Consumos de Corriente
| *Componente*                   | *Consumo de I(mA)* | *Voltaje de Operacion (V)* | *Tipo de comunicacion* |
|----------------------------------|----------------------|------------------------------|--------------------------|
| ESP32­-WROVER­-B                 |          240         |              3,3             |            --            |
| NEO-6M v2 (Gps)                  |          95          |              3,3             |           Uart           |
| MÓDULO SENSOR LDR                |          50          |              3,3             |           Gpio           |
| GP2YOA21YKOF (sensor proximidad) |          30          |               5              |            ADC           |
| lCC 128x64 (pantalla)            |          330         |               5              |            I2c           |
| Tira led                         |          480         |               5              |           Gpio           |
| Aro led                          |          700         |               5              |           Gpio           |
| RFID                             |          28          |              3,3             |            Spi           |
| sim                              |          200         |              4.1             |           Uart           |
## Diseño de PCB
Para el diseño de la PCB se empleó el programa KiCad, mediante el cual se obtuvieron los siguientes resultados de cada una de las secciones de la PCB completa.
### Sección de alimentación
En la sección de alimentación se propueso el uso de tres reguladores, dos de ellos de 5V a 3.3V, uno para alimentación de la ESP32 y otro para alimentación de otros periféricos, de  modo que no fuera necesario su uso permanente, y un regulador de 5V a 4.1V, ya que éste es el voltaje requerido para la operación del módulo SIM800L de acuerdo con sus especificaciones:

![image](https://user-images.githubusercontent.com/60418323/206111526-d6cc1a9b-e4cc-47f2-b429-64a9e6cabeed.png)
![image](https://user-images.githubusercontent.com/60418323/206111885-528935cf-ba19-4fef-a2d5-b87b858fbbee.png)
![image](https://user-images.githubusercontent.com/60418323/206112675-26aae2c5-32c2-4ed2-8652-f4e6926abbb2.png)


### Sección Luces Delanteras
Para la luz delantera y las señales del joystick y la pantalla por I2C se empleó un conector RJ45, como se muestra en la imagen:

![image](https://user-images.githubusercontent.com/60418323/206114310-1c640550-51ca-49b0-8c5a-2674cb1efb91.png)

### Sección Luces Traseras
Del mismo modo se realizó para las luces traseras y las señales del infrarrojo:

![image](https://user-images.githubusercontent.com/60418323/206172372-6d94e077-81cb-4a68-bf74-b4e90ecca1de.png)


### Sección UART-USB
Para la comunicación por UART para la programación de la tarjeta se empleó un modulo CP2104 y una entrada USB, cuyo diseño en el esquemático en KiCad fue:

![image](https://user-images.githubusercontent.com/60418323/206115108-0208a8a0-a2c3-461f-b812-beb7e8b31638.png)

### Sección LDR
Para el módulo LDR se implementó un circuito cuya salida es 1 cuando está oscuro y 0 cuando está claro.
![image](https://user-images.githubusercontent.com/60418323/206149787-46877208-05c7-4ea2-8013-0da74372f98e.png)


### Sección Acondicionamiento ESP
Para el acondicionamiento de la ESP32 se consideraron aspectos como la disponibilidad de pines de acuerdo con su hoja de datos y asegurar su asignación cuando se requieren tareas específicas, como la implementación de protocolos de comunicación como SPI o UART, además, se diseñaron otros requerimientos básicos como los botones de boot y reset para posibilitar la programación de la placa, un led de encendido y un led de programación para que el usuario pueda verificar con facilidad si la placa funciona apropiadamente.
![image](https://user-images.githubusercontent.com/60418323/206117242-49583011-ac72-42b2-94dd-d451f3cb6e3e.png)

### Sección Conectores Sensores
Para especificar las conexiones de otros sensores se definieron las conexiones como se muestra a continuación:

![image](https://user-images.githubusercontent.com/60418323/206119853-621306cc-e142-47a1-b4fe-0a44bf8b7206.png)

## Ruteo y consideraciones
Al finalizar el diseño del esquemático se realiza el ruteo, y se observan sus resultados y los del visor 3D.
![image](https://user-images.githubusercontent.com/60418323/206139542-93b75325-27c9-44ba-995b-9761a11847d2.png)
![image](https://user-images.githubusercontent.com/60418323/206139673-57c55540-9621-408f-b999-9a9f21980720.png)

## Fabricación Placa
La fabricación de la placa se realizó con la empresa JLC, el tiempo de llegada fue alrededor de 19 días debido a retrasos en la entrega, y el costo total fue de 12USD.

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
### SIM800L
Para la prueba de éste módulo se emplearon dos códigos, uno para realizar llamadas y otro para enviar mensajes.
#### Para llamadas:
```
 #include <SoftwareSerial.h>  //Incluir Libreria SoftwareSerial

 SoftwareSerial MOD_SIM800L(7, 8); // Se declaran los pines del arduino uno D7 y D8
                                   //(RX Del Modulo SIM800l), (TX Del Modulo SIM800l)

 void setup(){
  Serial.begin(115200);
  MOD_SIM800L.begin(115200);
 }

  void loop(){
  
   if (MOD_SIM800L.available()){         // Obtiene el número de bytes (caracteres) disponibles 
     Serial.write(MOD_SIM800L.read());   // para su lectura desde el puerto serie.
   }
  
   if (Serial.available()){
    while(Serial.available()) {
     MOD_SIM800L.write(Serial.read());
    }
     MOD_SIM800L.println();
   }
}
```
#### Para mensajes:
```
  
#include <SoftwareSerial.h>
  
//Pulsador para enviar el Mensaje
#define SIM800_PULSADOR 9

int contador = 0;
 
//Se declara los pines en el arduino Uno
SoftwareSerial MOD_SIM800L(7, 8);
 
void setup() {
  //Se establece la velocidad para el puerto serie
  Serial.begin(115200);
  while(!Serial);
   
  //Velocidad de trabajo entre el Arduino Uno y el Modulo SIM800L
  MOD_SIM800L.begin(115200);
  delay(1000);
 
  pinMode (SIM800_PULSADOR, INPUT);
 }
 
void loop() {

  if((digitalRead(SIM800_PULSADOR) == 1)&&(contador == 0)){
  Serial.println("Configuracion Completa!");
  Serial.println("Enviando SMS...");
   
  //Se establece el formato de SMS en ASCII
  MOD_SIM800L.write("AT+CMGF=1\r\n");
  delay(1000);
 
  //Enviar comando para un nuevos SMS al numero establecido
  MOD_SIM800L.write("AT+CMGS=\"3163541550\"\r\n");
  delay(1000);
   
  //Enviar contenido del SMS
  MOD_SIM800L.write("Holauwu");
  delay(1000);
   
  //Enviar Ctrl+Z 
  MOD_SIM800L.write((char)26);
  delay(1000);
     
  Serial.println("Mensaje enviado!");
  }
}
```

### GPS

Para el módulo GPS el código empleado para obtener las coordenadas en tiempo real es:
```
#include <TinyGPSPlus.h>


// The TinyGPSPlus object


TinyGPSPlus gps;


void setup() {


  Serial.begin(9600);


  Serial2.begin(9600);


  delay(3000);


}


void loop() {


  //updateSerial();


  while (Serial2.available() > 0)


    if (gps.encode(Serial2.read()))


      displayInfo();


  if (millis() > 5000 && gps.charsProcessed() < 10)


  {


    Serial.println(F("No GPS detected: check wiring."));


    while (true);


  }


}


void displayInfo()


{


  Serial.print(F("Location: "));


  if (gps.location.isValid()){


    Serial.print("Lat: ");


    Serial.print(gps.location.lat(), 6);


    Serial.print(F(","));


    Serial.print("Lng: ");


    Serial.print(gps.location.lng(), 6);


    Serial.println();


  }  


  else


  {


    Serial.print(F("INVALID"));


  }


}


void updateSerial()


{


  delay(500);


  while (Serial.available())


  {


    Serial2.write(Serial.read());//Forward what Serial received to Software Serial Port


  }


  while (Serial2.available())


  {


    Serial.write(Serial2.read());//Forward what Software Serial received to Serial Port

  }
  }
```

## Prueba de componentes en la placa
## Diseños 3D

![image](https://user-images.githubusercontent.com/60418323/206158208-82844e32-2c18-41fb-9c13-4a71fe04084d.png)
![image](https://user-images.githubusercontent.com/60418323/206193920-cddc9a24-3c16-479e-8508-960817a2a55b.png)


## Brochure
![Brochure Embebidos](https://user-images.githubusercontent.com/60418323/206204106-77b36d36-89f5-4fa4-a089-5cd93d20dd7a.png)
re

## Problemas
- El regulador de voltaje SPX3819M5-L-3-3 no funcionó apropiadamente, dado que el voltaje de salida fue siempre muy cercano a cero, a pesar de que se realizaron varias pruebas cambiando el regulador, los valores de los componentes de capacitancia y resistencia y la configuración en que se emplearon. Como solución, se optó por cambiar el regulador a un MIC5219, que también entregaba 3.3V y 500mA, y con el cual se obtuvo un comportamiento satisfactorio sin modificaciones al circuito original.
Posteriormente se identificó que una posible solución al problema con el regulador inicial era que estaba siendo probado sin carga a la salida, la cual no es necesaria al usar el MIC5219 de acuerdo con las especificaciones de su hoja de datos.
- El desarrollo del software, principalmente en la implementación de protocolos UART y SPI se dificultó debido a los pocos ejemplos existentes en RIOT, de manera que sólo fue posible ejecutar los programas de *periph/spi* cuyo máximo resultado obtenido fue el estado boot del RFID. 
## Recomendaciones 
- De acuerdo con la experiencia adquirida, no es recomendable la implementación de UART empleando RIOT considerando la reducida documentación que existe acerca de ello y las dificultades que esto puede desencadenar al comprometer la posibilidad de utilizar periféricos centrales que empleen este protocolo.
- Al momento de la asignación de pines es necesario tener claridad sobre las limitaciones que presentan algunos de ellos para evitar realizar un diseño que posteriormente represente problemas en el desarrollo del proyecto.