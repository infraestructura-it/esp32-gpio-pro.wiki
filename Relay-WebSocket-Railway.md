# Relay WebSocket — Despliegue en Railway / Railway Deployment

---

## 🇪🇸 Descripción

Servidor Node.js que actúa como intermediario WebSocket entre la PWA y el ESP32. No almacena ni procesa datos — solo reenvía mensajes entre los dos extremos.

**URL pública:** `https://iit-relay-production.up.railway.app`

### Arquitectura

```
PWA (cliente)                    ESP32-S3 (device)
      │                                  │
      │  wss://.../ws?role=client        │  wss://.../ws?role=device
      └──────────────┬───────────────────┘
                     │
            Railway Relay
            (solo reenvía)
```

### Endpoints

| Endpoint | Método | Descripción |
|----------|--------|-------------|
| `/health` | GET | Estado del servidor |
| `/api/rooms` | GET | Dispositivos conectados |
| `/proxy` | GET/POST/OPTIONS | Proxy REST → ESP32 |
| `/ws` | WebSocket | Conexión de devices y clientes |

---

## 🇪🇸 Despliegue en Railway

### Paso 1 — Subir a GitHub

```powershell
cd iit-relay
git add .
git commit -m "deploy"
git push
```

### Paso 2 — Crear proyecto en Railway

1. Ir a [railway.app](https://railway.app) → login con GitHub
2. **New Project → Deploy from GitHub repo**
3. Seleccionar `infraestructura-it/iit-relay`

### Paso 3 — Variables de entorno

En Railway → tu servicio → **Variables**:

```
RELAY_SECRET=tu_clave_secreta
```

### Paso 4 — Obtener URL pública

Railway → Settings → **Networking → Generate Domain**

URL generada:
```
iit-relay-production.up.railway.app
```

### Paso 5 — Verificar

```
https://iit-relay-production.up.railway.app/health
```

Respuesta esperada:
```json
{"ok":true,"rooms":0,"connections":0}
```

---

## 🇪🇸 Configuración en el ESP32

En la UI web del ESP32 → tab **Relay**:

```
Host:   iit-relay-production.up.railway.app
Port:   443
Token:  tu_clave_secreta
TLS:    ON
```

Guardar → Conectar.

Verificar en:
```
https://iit-relay-production.up.railway.app/api/rooms
```

Respuesta cuando el ESP32 está conectado:
```json
{
  "307A7ED4DB1C": {
    "deviceOnline": true,
    "clients": 0,
    "lastSeen": "2026-04-19T..."
  }
}
```

---

## 🇪🇸 Protocolo de mensajes

### Device → Relay → Clients

```json
// Estado completo de pines
{"type":"STATE","pins":[...]}

// Cambio de un pin
{"type":"PIN_CHANGE","pin":4,"mode":"output","value":1}

// Respuesta proxy REST
{"type":"PROXY_RES","reqId":"abc","status":200,"body":"..."}
```

### Clients → Relay → Device

```json
// Control via WebSocket
{"cmd":"mode","pin":4,"mode":"output"}
{"cmd":"digital","pin":4,"state":1}
{"cmd":"pwm","pin":4,"duty":128}
{"cmd":"all_off"}
{"cmd":"GET_STATE"}
{"cmd":"PING"}

// Proxy REST
{"type":"PROXY_REQ","reqId":"abc","method":"POST","path":"/api/login","body":"..."}
```

---

## 🇺🇸 Description

Node.js WebSocket relay server acting as an intermediary between the PWA and the ESP32. It does not store or process data — it only forwards messages between the two endpoints.

### Railway Deployment

1. Push repo to GitHub
2. Create project at [railway.app](https://railway.app) → Deploy from GitHub
3. Set environment variable: `RELAY_SECRET=your_secret`
4. Generate domain in Settings → Networking
5. Verify: `https://your-relay.up.railway.app/health`
