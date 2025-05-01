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


