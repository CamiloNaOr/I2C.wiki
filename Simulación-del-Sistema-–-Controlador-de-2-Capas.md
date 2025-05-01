# Simulación del Sistema – Controlador de 2 Capas

Esta sección documenta la simulación del sistema utilizando dos Arduino Uno en Tinkercad, replicando la comunicación entre un controlador maestro y un periférico esclavo mediante I2C. El objetivo fue validar la lectura de temperatura con un sensor LM35, la transmisión del dato por I2C, y la activación de un LED cuando se supera un umbral crítico (30 °C).

---

## Diagrama de Actividad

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
```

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

## Resultados de la Simulación

Durante la simulación en Tinkercad se realizaron pruebas modificando manualmente el valor simulado de temperatura en el sensor LM35. El sistema reaccionó correctamente a los distintos escenarios planteados:

| Temperatura simulada | LED encendido | Salida esperada en el Monitor Serial      |
|----------------------|---------------|-------------------------------------------|
| 25 °C                | No            | Temperatura recibida: 25 °C               |
| 32 °C                | Sí            | Temperatura recibida: 32 °C               |
| 29 °C                | No            | Temperatura recibida: 29 °C               |
| 35 °C                | Sí            | Temperatura recibida: 35 °C               |

**Observaciones:**
- La comunicación I2C entre los dos Arduinos se mantuvo estable durante todas las iteraciones.
- El sistema responde adecuadamente en tiempo real (<1 segundo de latencia).
- La lógica de control se comportó de forma predecible y precisa ante los diferentes valores simulados.

---

## Conclusiones

La simulación permitió validar los elementos clave del sistema de control distribuido:

- La lectura de temperatura a través del sensor LM35 fue funcional y precisa.
- La transmisión del dato por medio del protocolo I2C se estableció correctamente entre el maestro (Arduino Uno) y el esclavo (otro Arduino Uno).
- La condición de activación del actuador (LED) funcionó correctamente cuando la temperatura superó los 30 °C.
- El uso de Tinkercad facilitó la verificación previa del comportamiento del sistema antes de su implementación física con ESP32 y Arduino Uno reales.

Estas pruebas confirmaron la viabilidad del diseño lógico y funcional del sistema de control de temperatura por capas.
