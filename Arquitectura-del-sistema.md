# Arquitectura del sistema / System Architecture

---

## 🇪🇸 Arquitectura

### Diagrama general

```
┌─────────────────────────────────────────────────────────────┐
│                     RED LOCAL (WiFi)                        │
│                                                             │
│   Navegador / PWA ──HTTP/WS──► ESP32-S3 :80/:81           │
│   http://192.168.x.x                                        │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                     ACCESO REMOTO                           │
│                                                             │
│   PWA (GitHub Pages)                                        │
│   https://infraestructura-it.github.io/iit-gpio-pro-app/   │
│          │                                                  │
│          │ wss://                    wss://                 │
│          ▼                              ▲                   │
│   Railway Relay ◄────────────────────── ESP32-S3            │
│   iit-relay-production.up.railway.app                      │
│          │                                                  │
│          │ /proxy (REST)             /ws (WebSocket)        │
│          └──────────────────────────────────────────────────┘
```

### Flujo de datos

```
CONTROL DE PIN (ejemplo: activar GPIO 4)
─────────────────────────────────────────
1. Usuario toca toggle en la PWA
2. PWA envía via WebSocket:
   ws.send({"cmd":"digital","pin":4,"state":1})
3. Relay reenvía el mensaje al ESP32
4. ESP32 ejecuta digitalWrite(GPIO4, HIGH)
5. ESP32 guarda estado en NVS
6. ESP32 broadcast buildStateJSON()
7. Relay reenvía el estado a la PWA
8. PWA actualiza la UI en tiempo real

LOGIN (via proxy REST)
──────────────────────
1. POST https://relay/proxy?id=DEVICE&path=/api/login
2. Relay envía PROXY_REQ al ESP32 via WebSocket
3. ESP32 valida credenciales, crea sesión, responde PROXY_RES
4. Relay devuelve el token a la PWA
5. PWA guarda el token en localStorage
```

### Componentes

| Componente | Tecnología | Puerto | Protocolo |
|-----------|-----------|--------|-----------|
| ESP32-S3 web server | WebServer (Arduino) | 80 | HTTP/REST |
| ESP32-S3 WebSocket | WebSocketsServer | 81 | WS |
| ESP32-S3 relay client | WebSocketsClient | — | WSS (cliente) |
| Railway Relay | Node.js + ws | 443 | WSS |
| GitHub Pages PWA | HTML/CSS/JS | 443 | HTTPS/WSS |

### Versiones del firmware

| Versión | Cambios |
|---------|---------|
| v1.0 | Port WROOM → ESP32-S3, tabla de pines S3, Relay WebSocket |
| v1.1 | Restauración de estado GPIO tras power-off |
| v2.0 | OTA por navegador (Update.h), partición Minimal SPIFFS |
| v2.1 | Tab Relay en UI web, configuración visual |
| v3.0 | wsHandleControl — control de pines via WebSocket |

---

## 🇺🇸 Architecture

### Overview Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                     LOCAL NETWORK (WiFi)                    │
│                                                             │
│   Browser / PWA ──HTTP/WS──► ESP32-S3 :80/:81             │
│   http://192.168.x.x                                        │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                     REMOTE ACCESS                           │
│                                                             │
│   PWA (GitHub Pages)                                        │
│   https://infraestructura-it.github.io/iit-gpio-pro-app/   │
│          │                                                  │
│          │ wss://                    wss://                 │
│          ▼                              ▲                   │
│   Railway Relay ◄────────────────────── ESP32-S3            │
│   iit-relay-production.up.railway.app                      │
└─────────────────────────────────────────────────────────────┘
```

### Data Flow

```
PIN CONTROL (example: activate GPIO 4)
───────────────────────────────────────
1. User taps toggle in PWA
2. PWA sends via WebSocket:
   ws.send({"cmd":"digital","pin":4,"state":1})
3. Relay forwards message to ESP32
4. ESP32 executes digitalWrite(GPIO4, HIGH)
5. ESP32 saves state to NVS
6. ESP32 broadcasts buildStateJSON()
7. Relay forwards state to PWA
8. PWA updates UI in real time
```
