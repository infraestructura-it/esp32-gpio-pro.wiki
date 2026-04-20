# Firmware ESP32-S3 — Instalación y configuración / Setup and Configuration

---

## 🇪🇸 Instalación

### Requisitos

- Arduino IDE 2.x
- ESP32 board package v3.x
- Módulo: ESP32-S3-N16R8 o compatible

### Librerías requeridas

Instalar desde **Tools → Manage Libraries**:

| Librería | Autor | Versión |
|----------|-------|---------|
| WebSockets | Markus Sattler | ≥ 2.4 |
| ArduinoJson | Benoit Blanchon | v7 |
| PubSubClient | Nick O'Leary | ≥ 2.8 |

`Update.h` viene incluida en el SDK del ESP32.

### Configuración Arduino IDE

```
Board:              ESP32S3 Dev Module
Flash Size:         4MB
Partition Scheme:   Minimal SPIFFS (1.9MB APP with OTA / 128KB SPIFFS)
USB CDC On Boot:    Enabled
Upload Speed:       921600
```

> ⚠️ **Minimal SPIFFS es obligatorio para OTA.** Con Huge APP no hay espacio para las dos particiones.

### Primer uso

1. Flashear con `DEBUG_MODE 0`
2. El ESP32 levanta AP: **`ESP32-GPIO-PRO`** (sin contraseña)
3. Conectarse al AP desde cualquier dispositivo
4. Abrir `http://192.168.4.1`
5. Completar el formulario:
   - SSID y contraseña WiFi
   - Usuario admin + contraseña
   - Timezone (`-5` para Colombia)
6. El ESP32 se reinicia y conecta a la red
7. La IP aparece en el Serial Monitor

### Reset total

```
Serial Monitor → escribir 'r' + Enter
```
O mantener presionado **BOOT (GPIO 0)** durante 3 segundos.

Borra toda la NVS: WiFi, usuarios, scheduler, MQTT, Relay, estado GPIO.

---

## 🇪🇸 Mapa de pines

| Índice | GPIO | OUT | IN | PWM | ADC | Notas |
|--------|------|-----|----|-----|-----|-------|
| 0 | 1 | ✓ | ✓ | ✓ | — | |
| 1 | 2 | ✓ | ✓ | ✓ | — | LED onboard |
| 2 | 3 | ✓ | ✓ | ✓ | — | |
| 3 | 4 | ✓ | ✓ | ✓ | ✓ | |
| 4 | 5 | ✓ | ✓ | ✓ | ✓ | |
| 5 | 7 | ✓ | ✓ | ✓ | — | |
| 6 | 8 | ✓ | ✓ | ✓ | — | |
| 7 | 9 | ✓ | ✓ | ✓ | — | |
| 8 | 12 | ✓ | ✓ | ✓ | — | |
| 9 | 13 | ✓ | ✓ | ✓ | — | |
| 10 | 14 | ✓ | ✓ | ✓ | — | |
| 11 | 15 | ✓ | ✓ | ✓ | — | |
| 12 | 16 | ✓ | ✓ | ✓ | — | |
| 13 | 17 | ✓ | ✓ | ✓ | — | |
| 14 | 18 | ✓ | ✓ | ✓ | — | |
| 15 | 21 | ✓ | ✓ | ✓ | — | |
| 16 | 26 | ✓ | ✓ | ✓ | — | |
| 17 | 33 | ✓ | ✓ | ✓ | ✓ | |
| 18 | 34 | ✓ | ✓ | ✓ | ✓ | |
| 19 | 35 | ✓ | ✓ | ✓ | ✓ | |
| 20 | 36 | ✓ | ✓ | ✓ | ✓ | |
| 21 | 37 | — | ✓ | — | ✓ | Solo INPUT/ADC |

> GPIOs 6-11 y 22-24 reservados internamente en el ESP32-S3.

---

## 🇪🇸 Persistencia NVS

### Namespaces

| Namespace | Contenido |
|-----------|-----------|
| `cfg` | WiFi, usuarios, timezone |
| `names` | Nombres personalizados de pines |
| `sched` | Eventos del scheduler |
| `gpiostate` | Modo, valor y frecuencia de cada GPIO |
| `mqttcfg` | Configuración MQTT completa |
| `netcfg` | IP estática, gateway, DNS |
| `relaycfg` | Host, puerto, token, TLS del relay |

### Estado GPIO

El estado físico de los pines se guarda automáticamente en NVS cada vez que cambia desde cualquier origen (UI web, API REST, Scheduler, Relay). Al encender, `restoreGPIOState()` aplica físicamente el estado guardado.

---

## 🇺🇸 Installation

### Requirements

- Arduino IDE 2.x
- ESP32 board package v3.x
- Module: ESP32-S3-N16R8 or compatible

### Required Libraries

Install from **Tools → Manage Libraries**:

| Library | Author | Version |
|---------|--------|---------|
| WebSockets | Markus Sattler | ≥ 2.4 |
| ArduinoJson | Benoit Blanchon | v7 |
| PubSubClient | Nick O'Leary | ≥ 2.8 |

### Arduino IDE Settings

```
Board:              ESP32S3 Dev Module
Flash Size:         4MB
Partition Scheme:   Minimal SPIFFS (1.9MB APP with OTA / 128KB SPIFFS)
USB CDC On Boot:    Enabled
Upload Speed:       921600
```

### First Use

1. Flash with `DEBUG_MODE 0`
2. ESP32 creates AP: **`ESP32-GPIO-PRO`** (no password)
3. Connect to the AP
4. Open `http://192.168.4.1`
5. Fill in the provisioning form
6. ESP32 restarts and connects to your network
7. IP address shown in Serial Monitor
