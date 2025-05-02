# Diagrama de actividad
```mermaid
flowchart TD
    A[Inicio del programa] --> B[Inicializar Serial, I2C y LED]
    B --> C[Conectar a Wi-Fi]
    C --> D[Loop principal]

    D --> E[Solicitar 4 bytes al esclavo por I2C]
    E --> F{Datos completos recibidos?}
    F -- No --> G[Imprimir error de datos]
    F -- Sí --> H[Convertir bytes a float]

    H --> I[Mostrar temperatura por Serial]
    I --> J{Temperatura > 30°C?}
    J -- Sí --> K[Encender LED]
    J -- No --> L[Apagar LED]

    K --> M[Wi-Fi conectado?]
    L --> M

    M -- No --> N[Intentar reconectar Wi-Fi]
    M -- Sí --> O[Crear URL con API Key y temperatura]
    O --> P[Enviar datos a ThingSpeak]
    P --> Q[Esperar 20 segundos]
    N --> Q
    G --> Q
    Q --> D
```
---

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
## Configuración

Son parametros requeridos por la biblioteca WiFi para acceder a una red y posteriormente conectarse a la api de ThingSpeak y subir los datos obtenidos

```cpp
const char* ssid = "TU_SSID";              // Nombre de red Wi-Fi
const char* password = "TU_PASSWORD";      // Contraseña Wi-Fi

const char* server = "http://api.thingspeak.com/update";
const char* apiKey = "TU_API_KEY";         // Clave de escritura de tu canal de ThingSpeak, es necesario colocar la llave de escritura en este caso

const int ledPin = 2;                      // GPIO 2 — LED integrado (ajustable), tambien enciende un LED externo en caso de ser necesario
```

---

## Función `setup()`

Inicializa:
- Monitor serial
- Comunicación I2C (`Wire.begin(SDA, SCL)`)
- Pin del LED
- Conexión Wi-Fi

```cpp
void setup() {
  Serial.begin(115200); // Canal seial para monitoreo por medio del IDE
  Wire.begin(21, 22); // Pines GPIO, SDA=21, SCL=22
  pinMode(ledPin, OUTPUT);
  digitalWrite(ledPin, LOW);

  // Conexion Wi-Fi 
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println(" ¡Conectado al la red!");
}
```

---

## Función `loop()`

Se ejecuta cada 20 segundos para:
1. Solicitar 4 bytes (float) desde el esclavo por I2C (dirección 8)
2. Convertir los bytes en un `float`
3. Encender el LED si la temperatura supera los 30.0 °C
4. Enviar la temperatura a ThingSpeak mediante HTTP

```cpp
void loop() {
  Wire.requestFrom(8, sizeof(float));
  byte buffer[sizeof(float)];
  int index = 0;
  while (Wire.available() && index < sizeof(float)) {
    buffer[index++] = Wire.read();
  }

  if (index == sizeof(float)) {
    float receivedTemperature;
    memcpy(&receivedTemperature, buffer, sizeof(float));
    Serial.print("Temperatura recibida: ");
    Serial.println(receivedTemperature, 2);

    // Control del LED
    digitalWrite(ledPin, receivedTemperature > 30.0 ? HIGH : LOW);

    // Envío a ThingSpeak
    if (WiFi.status() == WL_CONNECTED) {
      HTTPClient http;
      String url = String(server) + "?api_key=" + apiKey + "&field1=" + String(receivedTemperature, 2);
      http.begin(url);
      int httpResponseCode = http.GET();
      if (httpResponseCode > 0) {
        Serial.print("Respuesta de ThingSpeak: ");
        Serial.println(httpResponseCode); // Codigos estandar de http, lo esperado es un codigo 200
      } else {
        Serial.print("Error HTTP: ");
        Serial.println(httpResponseCode);
      }
      http.end();
    } else {
      Serial.println("Wi-Fi desconectado. Reconectando...");
      WiFi.begin(ssid, password);
    }

  } else {
    Serial.println("Datos de temperatura incompletos."); // Utilizado en caso de una posible perdida de datos en la transmisión
  }

  delay(20000); // Límite mínimo de actualización de ThingSpeak: cada 15s
}
```

# Dispositivo Esclavo Arduino UNO: Sensor de temperatura + Envío de datos normalizados al maestro

Se utiliza en el montaje un Arduino para:
- Obtener las lecturas de un sensor LM35
- Convertir la entrada análoga en mV a °C según el Datasheet

## Bibliotecas Utilizadas

```cpp
#include <Wire.h>   // Comunicación I2C
```
## función `setup()`

Se definen variables que permiten configurar el pin de entrada, la resolución digital de la temperatura y comunicación serial en modo de slave
```cpp
#define ADC_VREF_mV 5000    // Valor de referencia del voltaje
#define ADC_RESOLUTION 1024 // Resolución de la captura de señal al ser convertida en celcius
#define PIN_LM35 A0         // Pin de entrada conectado a la salida del sensor

void setup() {
  Serial.begin(9600);         // Conexión serial con el IDE para monitoreo
  Wire.begin(8);              // Inicialización de operaciones utilizando comunicación serial con Wire en modo Esclavo
  Wire.onRequest(sendTemp);   // Handle del request por parte del Maestro para obtener la temperatura
}
```
## Función `sendTemp()`

Es la función encargada de medir y convertir la entrada del sensor LM35 para su posterior envío en el evento de que se pida datos
```cpp
void sendTemp() {
  int adcVal = analogRead(PIN_LM35);
  // convert the ADC value to voltage in millivolt
  float milliVolt = adcVal * (ADC_VREF_mV / ADC_RESOLUTION);
  // convert the voltage to the temperature in Celsius
  float tempC = milliVolt / 10;

  // send the temperature data to the master device byte by byte
  byte *bytePointer = (byte*) &tempC; // Se crea un array de bytes donde se coloca el valor float de la temperatura
  for (int i = 0; i < sizeof(float); i++){
    Wire.write(bytePointer[i]);
  }
}
```
## Resultados del montaje experimental

Con el montaje experimental se realizaron pruebas calentando el sensor LM35. El sistema reaccionó de la siguiente manera bajo distintas condiciones:

| Temperatura obtenida | LED encendido | Respuesta HTTP |
|----------------------|---------------|----------------|
| 30.4 °C              | Sí            | 200            |
| 28.4 °C              | No            | -1             |
| 27.6 °C              | No            | -1             |
| 23.2 °C              | No            | 200            |
| 19.2 °C              | No            | 200            |
| 19.6 °C              | No            | -1             |

---

# Conclusiones

- El sensor tiene muy buena respuesta y no muestra fallas
- La conexión esnte los dos microcontroladores es robusta y puede resistir un cambio de programa sobre la marcha de ser necesario, el maestro simplemente espera la conexión
- El envío de datos a ThingSpeak funciona, sin embargo, hay intermitencia al enviarlos, no siempre son cargados de manera exitosa y eso hace que se pierdan algunas lecturas