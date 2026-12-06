# Husillo_Control

Sistema de control de movimiento lineal de precisión para un motor paso a paso acoplado a un husillo, gestionado mediante un microcontrolador **ESP32** y controlado desde una interfaz de terminal en **Python**. 

Este proyecto constituye el subsistema de actuación lineal diseñado para su futura integración en el mecanismo de avance/retroceso de un **robot para colonoscopias**.

---

## Tabla de Contenidos
1. [Descripción General](#descripción-general)
2. [Arquitectura del Sistema](#arquitectura-del-sistema)
3. [Hardware y Pinout (ESP32)](#hardware-y-pinout-esp32)
4. [Parámetros Mecánicos y de Seguridad](#parámetros-mecánicos-y-de-seguridad)
5. [Instalación y Configuración](#instalación-y-configuración)
6. [Manual de Uso (Interfaz Python)](#manual-de-uso-interfaz-python)
7. [Protocolo de Comunicación Serial](#protocolo-de-comunicación-serial)
8. [Máquina de Estados y Lógica de Control](#máquina-de-estados-y-lógica-de-control)

---

## Descripción General

El sistema permite ejecutar desplazamientos absolutos, gestionar colas de trayectorias (hasta 100 movimientos consecutivos) y realizar rutinas automáticas de calibración (*homing*) con recuperación ante fallos mecánicos o activaciones inesperadas del sensor de límite[cite: 1, 2].

### Características principales:
* **Homing automático de doble etapa:** Aproximación rápida, retroceso (*backoff*) y aproximación lenta de alta precisión al iniciar el sistema.
* **Posicionamiento central automático:** Tras calibrar el origen (`0`), el carro se desplaza automáticamente al punto medio del recorrido (`80,000` pasos) quedando listo para operar.
* **Cola de movimientos (Buffer FIFO):** Permite enviar secuencias de hasta 100 posiciones encadenadas en una sola instrucción[cite: 1, 2].
* **Límites de software (Soft-Limits):** Restringe cualquier comando fuera del rango seguro `[1500, 159000]` pasos para evitar colisiones mecánicas.
* **Recuperación ante errores:** Si el sensor de *home* se activa inesperadamente durante una operación normal, el sistema recalibra su origen automáticamente y retoma el objetivo pendiente.

---

## Arquitectura del Sistema

```text
+-------------------+       Serial (UART)       +-------------------+       STEP/DIR       +--------------------+
|   PC / Terminal   | <=======================> |       ESP32       | ===================> | Driver Paso a Paso |
|   (Python CLI)    |       115200 baudios      |  (Firmware C++)   | <=================== |   + Motor Husillo  |
+-------------------+                           +-------------------+     Switch Home      +--------------------+
