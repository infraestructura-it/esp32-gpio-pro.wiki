# OTA — Actualización por navegador / Browser Firmware Update

---

## 🇪🇸 OTA

### Requisitos

- Partición **Minimal SPIFFS (1.9MB APP with OTA)** seleccionada en Arduino IDE
- Firmware compilado (`.bin`)

### Generar el .bin

```
Arduino IDE → Sketch → Export Compiled Binary
```

El archivo `.bin` se genera en la carpeta del proyecto.

### Actualizar desde la UI web

1. Abrir `http://IP_ESP32` → login como **admin**
2. Tab **OTA**
3. Click **SELECCIONAR .BIN** → elegir el archivo
4. Click **SUBIR FIRMWARE**
5. Barra de progreso en tiempo real
6. El ESP32 reinicia automáticamente (~5 segundos)
7. Reconectar al mismo IP

### Desde la PWA

1. Tab **Admin** → botón **ACTUALIZAR FIRMWARE**
2. Mismo proceso

### Cómo funciona internamente

```
Browser  ──POST /update (multipart .bin)──►  ESP32
                                              │
                                   Update.begin()
                                   Update.write() x chunks
                                   Update.end() ← verifica checksum
                                   server.send(200)
                                   ESP.restart()
```

El ESP32-S3 tiene dos particiones de app. La OTA escribe en la inactiva. Si falla, la partición activa original sigue intacta.

---

---

# Pruebas realizadas / Tests Performed

---

## 🇪🇸 Pruebas del sistema

### ✅ WebSocket local (puerto 81)

```javascript
// Verificado en consola del navegador
var ws = new WebSocket("ws://192.168.1.20:81");
ws.onopen = () => console.log("✓ Conectado");
ws.send(JSON.stringify({cmd:"GET_STATE"}));
// Respuesta: {"type":"STATE","pins":[22 pines]}
ws.send(JSON.stringify({cmd:"PING"}));
// Respuesta: {"type":"PONG"}
```

**Resultado:** ✅ Conecta y responde correctamente

### ✅ Relay Railway

```
https://iit-relay-production.up.railway.app/health
→ {"ok":true,"rooms":0,"connections":0}

https://iit-relay-production.up.railway.app/api/rooms
→ {"307A7ED4DB1C":{"deviceOnline":true,"clients":0}}
```

**Resultado:** ✅ Relay activo, ESP32 conectado como device

### ✅ CORS preflight

```powershell
Invoke-WebRequest -Method OPTIONS "https://iit-relay-production.up.railway.app/proxy?..." `
  -Headers @{"Origin"="https://infraestructura-it.github.io"}
→ StatusCode: 204
```

**Resultado:** ✅ CORS configurado correctamente

### ✅ Login via proxy relay

```
POST https://relay/proxy?id=307A7ED4DB1C&path=/api/login
{"user":"admin","pass":"..."}
→ {"ok":true,"token":"...","role":"admin"}
```

**Resultado:** ✅ Login funciona desde GitHub Pages via proxy

### ✅ PWA en GitHub Pages

```
https://infraestructura-it.github.io/iit-gpio-pro-app/
→ Carga correctamente
→ Login exitoso
→ 22 GPIOs visibles
→ Indicador RELAY activo
```

**Resultado:** ✅ PWA operativa con conexión relay

### ✅ Control de pines via WebSocket

```javascript
// Desde la consola de la PWA con relay activo
wsSend({cmd:"mode", pin:4, mode:"output"})
wsSend({cmd:"digital", pin:4, state:1})
// UI actualiza en tiempo real
```

**Resultado:** ✅ Control funciona via relay sin proxy REST

### ✅ Persistencia NVS

- Configurar GPIO 4 como OUTPUT HIGH
- Desconectar alimentación del ESP32
- Reconectar
- GPIO 4 vuelve a HIGH automáticamente

**Resultado:** ✅ Estado GPIO restaurado tras power-off

### ✅ OTA por navegador

- Compilar firmware con Arduino IDE (Export Compiled Binary)
- Subir .bin desde tab OTA
- ESP32 reinicia con firmware nuevo

**Resultado:** ✅ OTA funciona sin cable

---

## 🇺🇸 Tests Performed

### WebSocket Local

```javascript
var ws = new WebSocket("ws://192.168.1.20:81");
ws.onopen = () => console.log("Connected");
ws.send(JSON.stringify({cmd:"GET_STATE"}));
// Response: {"type":"STATE","pins":[22 pins]}
```
**Result:** ✅ Connects and responds correctly

### Railway Relay

```
/health → {"ok":true,"rooms":0,"connections":0}
/api/rooms → {"307A7ED4DB1C":{"deviceOnline":true}}
```
**Result:** ✅ Relay active, ESP32 connected

### PWA on GitHub Pages

```
https://infraestructura-it.github.io/iit-gpio-pro-app/
→ Loads correctly
→ Login successful
→ 22 GPIOs visible
→ RELAY indicator active
```
**Result:** ✅ PWA operational with relay connection

### NVS Persistence

- Set GPIO 4 as OUTPUT HIGH
- Disconnect ESP32 power
- Reconnect
- GPIO 4 returns to HIGH automatically

**Result:** ✅ GPIO state restored after power-off
