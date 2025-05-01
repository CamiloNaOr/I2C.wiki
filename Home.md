# Sistema de Monitoreo de Temperatura con Controlador de 2 Capas

Este proyecto implementa un sistema distribuido de monitoreo y control de temperatura basado en una arquitectura de 2 capas, utilizando comunicación I2C entre microcontroladores. La solución está compuesta por un **dispositivo periférico** (Arduino Uno) encargado de capturar datos de temperatura mediante un sensor LM35, y un **controlador central** (ESP32 o Arduino Uno en simulación) que recibe los datos, evalúa condiciones de alerta y activa un actuador (LED) si se supera un umbral crítico (30 °C).

El sistema se probó primero en entorno de simulación con Tinkercad para validar la lógica, y luego se implementó físicamente con hardware real. Además, los datos capturados pueden integrarse a plataformas IoT como ThingSpeak para visualización remota y análisis histórico.

---

## Objetivos del proyecto

- Diseñar una arquitectura modular para monitoreo de temperatura.
- Implementar comunicación I2C entre dos microcontroladores.
- Validar el funcionamiento mediante simulación y pruebas físicas.
- Automatizar la activación de alertas ante condiciones críticas.

---

## Componentes principales

- Arduino Uno (esclavo)
- ESP32 (maestro)
- Sensor de temperatura LM35
- LED con resistencia (actuador de alerta)
- Comunicación I2C
- Plataforma de simulación Tinkercad
- Plataforma IoT 

---

Este sistema es parte de un ejercicio académico enfocado en la integración de hardware, protocolos de comunicación y control automatizado en entornos embebidos.
