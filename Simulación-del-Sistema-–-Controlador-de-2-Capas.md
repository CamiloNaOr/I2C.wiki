# Simulación del Sistema – Controlador de 2 Capas

Esta sección documenta la simulación del sistema utilizando dos Arduino Uno en Tinkercad, replicando la comunicación entre un controlador maestro y un periférico esclavo mediante I2C. El objetivo fue validar la lectura de temperatura con un sensor LM35, la transmisión del dato por I2C, y la activación de un LED cuando se supera un umbral crítico (30 °C).

---

## Diagrama de Actividad

```mermaid
flowchart TD
    start([Inicio])
    sensor["Lectura de temperatura LM35"]
    enviar["Envío por I2C desde el esclavo"]
    recibir["Recepción de dato en el maestro"]
    evaluar{"¿Temperatura > 30°C?"}
    encender["Encender LED"]
    apagar["Apagar LED"]
    fin([Fin del ciclo])

    start --> sensor --> enviar --> recibir --> evaluar
    evaluar -- "Sí" --> encender --> fin
    evaluar -- "No" --> apagar --> fin

## Código – Arduino Uno (Esclavo)

# Responsabilidad: Leer la temperatura del sensor LM35 conectado en A0 y enviar el valor (en °C) al maestro vía I2C.

#include <Wire.h>

#define SENSOR_PIN A0
#define SLAVE_ADDRESS 0x08

void setup() {
  Wire.begin(SLAVE_ADDRESS); // Iniciar como esclavo
  Wire.onRequest(sendTemperature); // Configurar respuesta al maestro
}

void loop() {
  delay(100); // Espera pasiva
}

void sendTemperature() {
  int sensorValue = analogRead(SENSOR_PIN);
  float voltage = sensorValue * (5.0 / 1023.0);
  float temperatureC = voltage * 100.0; // LM35: 10mV por °C
  int temperatureInt = (int)temperatureC;
  Wire.write(temperatureInt);
}

## Código – Arduino Uno (Maestro)

#Responsabilidad: Solicitar periódicamente la temperatura al esclavo y encender un LED si la temperatura supera los 30 °C.

#include <Wire.h>

#define SLAVE_ADDRESS 0x08
#define LED_PIN 2

void setup() {
  Wire.begin(); // Iniciar como maestro
  pinMode(LED_PIN, OUTPUT);
  Serial.begin(9600); // Mostrar temperatura en monitor serial
}

void loop() {
  Wire.requestFrom(SLAVE_ADDRESS, 1); // Solicitar 1 byte

  if (Wire.available()) {
    int temperature = Wire.read();
    Serial.print("Temperatura recibida: ");
    Serial.print(temperature);
    Serial.println(" °C");

    if (temperature > 30) {
      digitalWrite(LED_PIN, HIGH);
    } else {
      digitalWrite(LED_PIN, LOW);
    }
  }

  delay(1000);
}

