# API REST y Comandos WebSocket / REST API & WebSocket Commands

---

## 🇪🇸 API REST

Todos los endpoints requieren header `X-Token` con el token obtenido en `/api/login`, excepto el login mismo.

### Autenticación

```http
POST /api/login
Content-Type: application/json

{"user":"admin","pass":"tu_contraseña"}
```

Respuesta:
```json
{"ok":true,"token":"ABC123...","role":"admin","user":"admin"}
```

### Endpoints completos

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| POST | `/api/login` | Obtener token |
| POST | `/api/logout` | Cerrar sesión |
| GET | `/api/state` | Estado de todos los pines |
| GET | `/api/info` | Info del dispositivo |
| GET | `/api/history` | Historial de eventos |
| POST | `/api/history/clear` | Limpiar historial |
| POST | `/api/all/off` | Apagar todos los outputs |
| GET | `/api/schedule` | Leer eventos scheduler |
| POST | `/api/schedule` | Crear evento |
| PUT | `/api/schedule/:id` | Editar evento |
| DELETE | `/api/schedule/:id` | Eliminar evento |
| GET | `/api/users` | Leer usuarios |
| POST | `/api/users` | Crear usuario |
| DELETE | `/api/users/:name` | Eliminar usuario |
| GET | `/api/wifi/status` | Estado WiFi |
| POST | `/api/wifi/scan` | Escanear redes |
| POST | `/api/wifi/connect` | Conectar a red |
| GET/POST | `/api/net/config` | Configuración de red |
| GET/POST | `/api/mqtt/config` | Configuración MQTT |
| GET/POST | `/api/relay/config` | Configuración Relay |
| POST | `/api/relay/enable` | Activar/desactivar Relay |
| POST | `/api/relay/connect` | Conectar Relay |
| POST | `/api/relay/disconnect` | Desconectar Relay |
| POST | `/update` | Subir firmware OTA (.bin) |

### Control de pines via REST (solo red local)

```http
POST /api/pin/4/mode
X-Token: ABC123
{"mode":"output"}

POST /api/pin/4/digital
X-Token: ABC123
{"state":1}

POST /api/pin/4/pwm
X-Token: ABC123
{"duty":128}

POST /api/pin/4/freq
X-Token: ABC123
{"freq":1000}
```

---

## 🇪🇸 Comandos WebSocket

El WebSocket corre en el **puerto 81** del ESP32. Desde cualquier red (local o via relay) se puede controlar via WS.

### Conexión local

```javascript
var ws = new WebSocket("ws://192.168.x.x:81");
```

### Conexión via relay

```javascript
var ws = new WebSocket(
  "wss://iit-relay-production.up.railway.app/ws?id=307A7ED4DB1C&role=client&token=Serafin123"
);
```

### Comandos disponibles

```javascript
// Obtener estado completo
ws.send(JSON.stringify({cmd:"GET_STATE"}))
// Respuesta: {"type":"STATE","pins":[...]}

// Ping
ws.send(JSON.stringify({cmd:"PING"}))
// Respuesta: {"type":"PONG"}

// Cambiar modo de un pin
ws.send(JSON.stringify({cmd:"mode", pin:4, mode:"output"}))
// Modos: "none" | "output" | "input" | "pwm" | "adc"

// Activar/desactivar OUTPUT
ws.send(JSON.stringify({cmd:"digital", pin:4, state:1}))  // HIGH
ws.send(JSON.stringify({cmd:"digital", pin:4, state:0}))  // LOW

// Activar (shortcut)
ws.send(JSON.stringify({cmd:"on",  pin:4}))
ws.send(JSON.stringify({cmd:"off", pin:4}))

// Control PWM
ws.send(JSON.stringify({cmd:"pwm",  pin:4, duty:128}))   // 0-255
ws.send(JSON.stringify({cmd:"freq", pin:4, freq:1000}))  // Hz

// Apagar todos
ws.send(JSON.stringify({cmd:"all_off"}))
```

### Eventos que llegan del ESP32

```javascript
ws.onmessage = function(e){
  var d = JSON.parse(e.data);

  if(d.type === "STATE"){
    // Estado completo de todos los pines
    console.log(d.pins);  // array de 22 pines
  }

  if(d.type === "PIN_CHANGE"){
    // Cambio en tiempo real
    console.log(d.pin, d.mode, d.value);
  }

  if(d.type === "SCHED_FIRED"){
    // El scheduler ejecutó un evento
    console.log(d.pin, d.action);
  }

  if(d.type === "PONG"){
    // Respuesta al PING
  }
};
```

---

## 🇺🇸 REST API

All endpoints require the `X-Token` header except `/api/login`.

```http
POST /api/login
{"user":"admin","pass":"password"}
→ {"ok":true,"token":"ABC123","role":"admin"}
```

## 🇺🇸 WebSocket Commands

```javascript
// Local connection
var ws = new WebSocket("ws://192.168.x.x:81");

// Remote via relay
var ws = new WebSocket(
  "wss://relay.railway.app/ws?id=DEVICE_ID&role=client&token=SECRET"
);

// Get full state
ws.send(JSON.stringify({cmd:"GET_STATE"}));

// Control pin
ws.send(JSON.stringify({cmd:"mode",    pin:4, mode:"output"}));
ws.send(JSON.stringify({cmd:"digital", pin:4, state:1}));
ws.send(JSON.stringify({cmd:"pwm",     pin:4, duty:128}));
ws.send(JSON.stringify({cmd:"all_off"}));
```
