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

El sistema permite ejecutar desplazamientos absolutos, gestionar colas de trayectorias (hasta 100 movimientos consecutivos) y realizar rutinas automáticas de calibración (*homing*) con recuperación ante fallos mecánicos o activaciones inesperadas del sensor de límite.

### Características principales:
* **Homing automático de doble etapa:** Aproximación rápida, retroceso (*backoff*) y aproximación lenta de alta precisión al iniciar el sistema.
* **Posicionamiento central automático:** Tras calibrar el origen (`0`), el carro se desplaza automáticamente al punto medio del recorrido (`80,000` pasos) quedando listo para operar.
* **Cola de movimientos (Buffer FIFO):** Permite enviar secuencias de hasta 100 posiciones encadenadas en una sola instrucción.
* **Límites de software (Soft-Limits):** Restringe cualquier comando fuera del rango seguro `[1500, 159000]` pasos para evitar colisiones mecánicas.
* **Recuperación ante errores:** Si el sensor de *home* se activa inesperadamente durante una operación normal, el sistema recalibra su origen automáticamente y retoma el objetivo pendiente.

---

## Arquitectura del Sistema

```text
+-------------------+       Serial (UART)       +-------------------+       STEP/DIR       +--------------------+
|   PC / Terminal   | <=======================> |       ESP32       | ===================> | Driver Paso a Paso |
|   (Python CLI)    |       115200 baudios      |  (Firmware C++)   | <=================== |   + Motor Husillo  |
+-------------------+                           +-------------------+     Switch Home      +--------------------+
```

1. **Firmware (`hus_firmware_esp32.ino`):** Implementado en C++ utilizando la librería `AccelStepper`. Gestiona el perfil trapezoidal de aceleración/velocidad, la máquina de estados, la cola circular de movimientos y las interrupciones por seguridad.
2. **Cliente (`main.py`):** Script interactivo en Python que establece la comunicación serial, ofrece un menú guiado y permite cargar trayectorias individuales o por lotes.

---

## Hardware y Pinout (ESP32)

| Componente / Señal | Pin ESP32 | Modo | Descripción |
| :--- | :---: | :---: | :--- |
| **STEP** | `GPIO 26` | `OUTPUT` | Tren de pulsos de paso hacia el driver. |
| **DIR** | `GPIO 27` | `OUTPUT` | Control de sentido de giro del motor. |
| **ENABLE** | `GPIO 25` | `OUTPUT` | Habilitación del driver (Activo en bajo: `LOW`). |
| **HOME_SWITCH** | `GPIO 33` | `INPUT_PULLUP` | Final de carrera de origen (Activo en bajo: `LOW` / NC o NO a GND). |

---

## Parámetros Mecánicos y de Seguridad

Estos valores están definidos como constantes en el firmware de la ESP32 y deben ajustarse únicamente si cambia la longitud física del husillo o el micropaso (*microstepping*) del driver:

| Parámetro | Valor | Unidad | Descripción |
| :--- | :---: | :---: | :--- |
| `TOTAL_TRAVEL_STEPS` | `160000` | pasos | Recorrido total útil del husillo. |
| `CENTER_POS` | `80000` | pasos | Posición de reposo inicial (mitad del recorrido). |
| `MIN_POSITION` | `1500` | pasos | Límite mínimo permitido por software. |
| `MAX_POSITION` | `159000` | pasos | Límite máximo permitido por software. |
| `BACKOFF_STEPS` | `1500` | pasos | Retroceso durante la rutina de calibración. |
| `MaxSpeed` | `4000` | pasos/s | Velocidad máxima de desplazamiento. |
| `Acceleration` | `1500` | pasos/s² | Aceleración y desaceleración del perfil trapezoidal. |
| `QUEUE_SIZE` | `100` | comandos | Capacidad máxima de la cola de movimientos. |

---

## Instalación y Configuración

### 1. Cargar Firmware en la ESP32
1. Abre el archivo `hus_firmware_esp32.ino` en **Arduino IDE** o **PlatformIO**.
2. Instala la librería **`AccelStepper`** (de Mike McCauley) desde el Gestor de Librerías.
3. Selecciona tu placa ESP32 y el puerto COM correspondiente, y sube el código.
4. **Importante:** Al energizar o subir el código, la ESP32 iniciará inmediatamente la rutina de *homing*. Asegúrate de que el husillo tenga el recorrido despejado.

### 2. Configurar Entorno en Python
Requiere **Python 3.7+** y la librería `pyserial`.

```bash
pip install pyserial
```

Antes de ejecutar el script, verifica el puerto serial asignado a la ESP32 en tu sistema operativo (Administrador de dispositivos en Windows o `ls /dev/tty*` en Linux/macOS) y actualiza la línea correspondiente en `main.py`:

```python
PORT = "COM4"      # Cambiar según el puerto asignado en tu equipo
BAUDRATE = 115200
```

---

## Manual de Uso (Interfaz Python)

Ejecuta el script principal desde tu terminal:

```bash
python main.py
```

Al iniciar, verás el menú principal con 3 opciones:

```text
==============================
CONTROL DE HUSILLO
==============================
1. Consultar instrucciones
2. Cargar instrucciones
3. Exit
==============================
```

### Opción 1: Consultar instrucciones (Modo Comando Individual)
Muestra la lista de comandos válidos y permite enviar instrucciones una por una en tiempo real (ideal para pruebas manuales, consultar estado o detener el sistema). Escribe `BACK` para volver al menú principal.

### Opción 2: Cargar instrucciones (Modo Trayectoria / Lote)
Permite programar una secuencia continua de hasta 100 posiciones absolutas separadas por comas. La ESP32 las almacenará en su cola interna y las ejecutará una tras otra sin pausas entre comandos.

**Ejemplo de entrada válida:**
```text
> MOVE:20000,MOVE:40000,MOVE:80000,MOVE:120000
```

### Opción 3: Exit
Cierra de forma segura el puerto serial y finaliza el programa en Python.

---

## Protocolo de Comunicación Serial

Si deseas integrar este controlador con otro software (por ejemplo, el módulo de visión o teleoperación del robot de colonoscopia), puedes comunicarte directamente por UART a **115200 baudios** enviando cadenas terminadas en salto de línea (`\n`):

| Comando | Parámetros | Descripción | Respuesta esperada |
| :--- | :--- | :--- | :--- |
| `STATUS` | Ninguno | Devuelve telemetría actual: posición (`POS`), estado (`STATE`), elementos en cola (`QUEUE`), objetivo (`TARGET`) y límites (`MIN`/`MAX`). | `POS:80000`, `STATE:IDLE`, etc. |
| `MOVE:<x>` | `<x>`: entero (`1500` - `159000`) | Mueve el carro a la posición absoluta `<x>`. Si está en movimiento, lo encola. Si `<x>` excede los límites, se recorta automáticamente al límite más cercano. | `OK` (o `QUEUE FULL` si hay 100 en cola) |
| `HOME` | Ninguno | Desplaza el carro a la posición central (`80000` pasos) sin recalibrar el sensor. | `OK` |
| `REHOME` | Ninguno | Ejecuta nuevamente la rutina completa de calibración física contra el sensor de límite. | `HOMING START` ... `READY` |
| `STOP` | Ninguno | Detiene el movimiento de forma controlada y guarda el objetivo actual. | `STOPPED` |
| `RUN` | Ninguno | Reanuda el desplazamiento hacia el objetivo guardado antes de ejecutar `STOP`. | `RUNNING` |

> **Nota:** Mientras el sistema se encuentra en proceso de calibración (`HOMING`), cualquier comando enviado será rechazado con la respuesta `BUSY HOMING`.

---

## Máquina de Estados y Lógica de Control

El firmware opera bajo una máquina de estados finitos no bloqueante:

1. **`STARTUP` -> `HOMING_FAST`:** El motor retrocede a `-3000 pasos/s` hasta presionar el `HOME_SWITCH`.
2. **`HOMING_BACKOFF`:** Al detectar el interruptor, avanza `1500 pasos` a `1000 pasos/s` para liberar el contacto mecánico.
3. **`HOMING_SLOW`:** Retrocede lentamente a `-400 pasos/s` hasta tocar nuevamente el interruptor. En ese instante fija el cero absoluto (`0`).
4. **`GO_CENTER`:** Avanza a `4000 pasos/s` hasta la posición `80000` (`CENTER_POS`) y emite `READY`.
5. **`IDLE` / `MOVING`:** Estados de espera y ejecución normal de la cola de movimientos.
6. **`STOPPED`:** Pausa activa reteniendo el objetivo actual.
7. **`ERROR_RECOVERY`:** Si en estado `IDLE` o `MOVING` (con posición > 200) se activa el sensor de *home* por deslizamiento o pérdida de pasos, el sistema guarda la posición objetivo pendiente, ejecuta un `REHOME` completo y al finalizar retoma automáticamente la trayectoria hacia el objetivo original.
