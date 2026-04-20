# App móvil PWA / Mobile App PWA

---

## 🇪🇸 Descripción

Progressive Web App para control del ESP32 GPIO PRO desde cualquier dispositivo. Funciona desde el navegador sin instalación, y puede agregarse a la pantalla de inicio de Android/iOS como app nativa.

**URL:** https://infraestructura-it.github.io/iit-gpio-pro-app/

### Características

| Feature | Estado |
|---------|--------|
| Login con token y sesión persistente | ✅ |
| Control GPIO — toggle, PWM slider, read digital/ADC | ✅ |
| WebSocket tiempo real (PIN_CHANGE automático) | ✅ |
| Scheduler — crear, editar, eliminar eventos | ✅ |
| Historial de eventos | ✅ |
| Panel Admin — usuarios, OTA | ✅ |
| Instalable (Add to Home Screen) | ✅ |
| Conexión dual WiFi local + Relay externo | ✅ |

### Instalación en Android

1. Abrir la URL en Chrome
2. Menú → **Agregar a pantalla de inicio**
3. La app queda instalada como app nativa

---

## 🇪🇸 Conexión dual

La PWA intenta conectar al ESP32 de dos formas automáticamente:

```
Abrir PWA
  │
  ├─ Intenta ws://IP_ESP32:81 (WiFi local, 3s timeout)
  │     ├─ Conecta → 🟢 LOCAL
  │     └─ Falla  → cae automático al relay
  │
  └─ wss://iit-relay-production.up.railway.app
             └─ 🟡 RELAY
```

El indicador en la cabecera muestra **LOCAL** (verde) o **RELAY** (amarillo).

### Login en modo HTTPS

Cuando la PWA corre desde GitHub Pages (HTTPS), el login va por el proxy del relay:

```
POST https://relay/proxy?id=DEVICE_ID&path=/api/login
  └─ Relay → PROXY_REQ → ESP32 → valida credenciales
  └─ ESP32 → PROXY_RES → Relay → devuelve token a PWA
```

### Control de pines via WebSocket

El control de GPIOs (modo, toggle, PWM) va directamente por WebSocket — sin REST — para máxima velocidad:

```javascript
// Cambiar modo
ws.send({"cmd":"mode","pin":4,"mode":"output"})

// Toggle HIGH/LOW
ws.send({"cmd":"digital","pin":4,"state":1})

// PWM
ws.send({"cmd":"pwm","pin":4,"duty":128})

// Apagar todo
ws.send({"cmd":"all_off"})
```

---

## 🇪🇸 Despliegue

### GitHub Pages

```bash
cd iit-gpio-pro-app
git add .
git commit -m "update"
git push
```

GitHub Pages despliega automáticamente en ~1 minuto.

### Estructura del repo

```
iit-gpio-pro-app/
├── index.html      ← app completa (HTML + CSS + JS)
├── manifest.json   ← hace la PWA instalable
├── sw.js           ← service worker (cache offline)
└── icons/
    ├── icon-192.png
    └── icon-512.png
```

---

## 🇺🇸 Description

Progressive Web App for controlling ESP32 GPIO PRO from any device. Works directly in the browser without installation, and can be added to the Android/iOS home screen as a native app.

**URL:** https://infraestructura-it.github.io/iit-gpio-pro-app/

### Dual Connection

The PWA automatically tries to connect to the ESP32 two ways:

```
Open PWA
  │
  ├─ Try ws://ESP32_IP:81 (local WiFi, 3s timeout)
  │     ├─ Connected → 🟢 LOCAL
  │     └─ Failed   → automatic fallback to relay
  │
  └─ wss://iit-relay-production.up.railway.app
             └─ 🟡 RELAY
```
