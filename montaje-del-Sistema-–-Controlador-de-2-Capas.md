# Dispositivo Maestro ESP32: Lectura de Temperatura + Alerta LED + Envío a ThingSpeak

Este proyecto utiliza un ESP32 para:
- Leer datos de temperatura desde un dispositivo esclavo mediante I2C.
- Encender un LED (Alarma) si la temperatura supera los 30°C.
- Enviar la temperatura a ThingSpeak a través de Wi-Fi periodicamente.

---

## Bibliotecas Utilizadas

```cpp
#include <WiFi.h>        // Conexión Wi-Fi
#include <HTTPClient.h>  // Solicitudes HTTP para enviar datos
#include <Wire.h>        // Comunicación I2C
```
# Dispositivo Esclavo Arduino UNO: Sensor de temperatura + Envío de datos normalizados al maestro

Se utiliza en el montaje un Arduino para:
- Obtener las lecturas de un sensor LM35
- Convertir la entrada análoga en mV a °C según el Datasheet

## Bibliotecas Utilizadas

```cpp
#include <Wire.h>   // Comunicación I2C
```
## SETUP

Se definen variables que permiten configurar el pin de entrada, la resolución digital de la temperatura y comunicación serial en modo de slave
```cpp
#define ADC_VREF_mV 5000    // Valor de referencia del voltaje
#define ADC_RESOLUTION 1024 // Resolución de la captura de señal al ser convertida en celcius
#define PIN_LM35 A0         // Pin de entrada conectado a la salida del sensor

void setup() {
  Serial.begin(9600);         // Conexión serial con el IDE para monitoreo
  Wire.begin(8);              // Inicialización de operaciones utilizando comunicación serial con Wire en modo Slave
  Wire.onRequest(sendTemp);   // Handle del request por parte del Maestro para obtener la temperatura
}
```

