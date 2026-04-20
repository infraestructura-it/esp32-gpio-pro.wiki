# Guión para video / Video Script

---

## 🇪🇸 Guión de demostración

### Estructura sugerida (5-8 minutos)

---

**[00:00 — 00:30] Intro**

> "Hola, soy Jairo Sepúlveda, Director General de Infraestructura-IT en Bogotá, Colombia. En este video les muestro el sistema IIT GPIO PRO — control remoto de GPIOs para ESP32-S3 que desarrollamos completamente desde cero."

Mostrar en pantalla:
- Logo IIT
- Diagrama de arquitectura del sistema
- Los tres repos en GitHub

---

**[00:30 — 01:30] Arquitectura**

> "El sistema tiene tres componentes. Primero, el firmware en el ESP32-S3 que controla 22 GPIOs con una interfaz web embebida. Segundo, un servidor relay en Railway que actúa como puente WebSocket. Y tercero, una app móvil PWA desplegada en GitHub Pages."

Mostrar en pantalla:
```
PWA (GitHub Pages)
       ↕ wss://
Railway Relay
       ↕ wss://
ESP32-S3
       ↕ GPIO
Hardware
```

---

**[01:30 — 03:00] Demostración local**

> "Primero vemos la interfaz web embebida directamente en el ESP32."

1. Abrir `http://192.168.1.21` en el navegador
2. Hacer login con admin
3. Mostrar los 22 GPIOs en el tab GPIOs
4. Activar un GPIO como OUTPUT y hacer toggle
5. Mostrar el LED onboard (GPIO 2) encendiéndose
6. Mostrar el tab Scheduler — crear un evento
7. Mostrar el tab Historial — ver el registro
8. Mostrar el tab Relay — configuración

---

**[03:00 — 05:00] Demostración remota (PWA)**

> "Ahora les muestro la app móvil desde GitHub Pages — esto funciona desde cualquier red, no solo la WiFi local."

1. Abrir `https://infraestructura-it.github.io/iit-gpio-pro-app/`
2. Hacer login
3. Mostrar indicador **RELAY** activo (amarillo)
4. Verificar `https://iit-relay-production.up.railway.app/api/rooms` — deviceOnline: true
5. Activar GPIO desde la PWA
6. Mostrar que el LED físico responde en tiempo real
7. Mostrar la actualización de la UI sin refrescar

---

**[05:00 — 06:30] OTA — Actualización sin cable**

> "Una de las características más útiles es la actualización OTA — podemos actualizar el firmware sin conectar un cable USB."

1. Arduino IDE → Sketch → Export Compiled Binary
2. En la UI del ESP32 → tab OTA
3. Seleccionar el .bin
4. Presionar SUBIR FIRMWARE
5. Mostrar la barra de progreso
6. ESP32 reinicia
7. Firmware actualizado

---

**[06:30 — 07:30] Persistencia NVS**

> "El firmware guarda el estado de todos los GPIOs en la memoria flash NVS. Si se va la luz, al volver todo recupera su estado anterior automáticamente."

1. Configurar GPIO 4 como OUTPUT HIGH
2. Desconectar el ESP32 físicamente
3. Reconectar
4. Mostrar que GPIO 4 vuelve a HIGH automáticamente

---

**[07:30 — 08:00] Cierre**

> "Todo el código fuente está disponible en GitHub bajo la organización infraestructura-it. Pueden encontrar el firmware, la app móvil y el relay. Si tienen preguntas o quieren implementarlo en sus proyectos, contáctenme."

Mostrar en pantalla:
- `github.com/infraestructura-it`
- Los tres repos
- LinkedIn / contacto IIT

---

## 🇪🇸 Checklist antes de grabar

- [ ] ESP32 conectado a la red WiFi local
- [ ] Relay conectado — verificar en `/api/rooms`
- [ ] PWA cargada y funcional
- [ ] LED físico conectado a GPIO 2 o GPIO 4 para demostración visual
- [ ] Arduino IDE abierto con el firmware listo para compilar
- [ ] Serial Monitor visible para mostrar logs del ESP32
- [ ] Pantalla dividida: UI del ESP32 y hardware físico visibles

---

## 🇺🇸 Video Script

### Suggested Structure (5-8 minutes)

**[00:00] Intro** — Present the system and architecture

**[01:30] Local Demo** — Show embedded web UI, GPIO control, scheduler

**[03:00] Remote Demo (PWA)** — GitHub Pages PWA via relay, real-time control

**[05:00] OTA Update** — Flash new firmware without USB cable

**[06:30] NVS Persistence** — GPIO state survives power-off

**[07:30] Closing** — GitHub repos, contact info

### Pre-recording Checklist

- [ ] ESP32 connected to WiFi
- [ ] Relay connected (verify at `/api/rooms`)
- [ ] PWA loaded and working
- [ ] Physical LED connected to GPIO 2 or 4
- [ ] Arduino IDE ready for compilation
- [ ] Serial Monitor visible
