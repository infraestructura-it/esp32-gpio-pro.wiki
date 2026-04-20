# Solución de problemas / Troubleshooting

---

## 🇪🇸 Problemas frecuentes

### ESP32 en loop de reboot (LoadProhibited)

**Síntoma:**
```
[BOOT] Iniciando tarea principal...
Guru Meditation Error: Core 1 panic'ed (LoadProhibited)
EXCVADDR: 0x00000000
```

**Causa:** Punteros nulos — objetos inicializados con `new` o `xTaskCreatePinnedToCore`.

**Solución:** El firmware usa objetos globales directos sin FreeRTOS:
```cpp
WebServer        server(HTTP_PORT);   // ✓ correcto
WebSocketsServer webSocket(WS_PORT); // ✓ correcto
// NO usar: WebServer* _srv = nullptr; // ✗ incorrecto
```

---

### WebSocket falla desde GitHub Pages

**Síntoma:**
```
WebSocket connection to 'ws://192.168.x.x:81' failed: Mixed Content
```

**Causa:** GitHub Pages sirve HTTPS — el browser bloquea conexiones `ws://` (no seguras).

**Solución:** Usar el relay Railway que provee `wss://` (seguro).

---

### CORS bloqueado al hacer fetch al relay

**Síntoma:**
```
Access to fetch at 'https://relay/proxy' has been blocked by CORS policy:
Response to preflight request doesn't pass access control check
```

**Causa:** El handler OPTIONS estaba después del handler `/proxy` en el relay.

**Solución:** El handler OPTIONS debe ser el primero en `requestHandler`:
```javascript
function requestHandler(req, res) {
  // PRIMERO — CORS preflight
  if (req.method === 'OPTIONS') {
    res.writeHead(204, {'Access-Control-Allow-Origin': '*', ...});
    res.end(); return;
  }
  // luego los demás handlers...
}
```

---

### Error de compilación: "inconsistent user-defined literal"

**Síntoma:**
```
error: inconsistent user-defined literal suffixes 'error' and 'No'
```

**Causa:** Comillas dobles sin escapar dentro de strings C++:
```cpp
response = "{"error":"No autorizado"}";  // ✗ incorrecto
```

**Solución:** Usar ArduinoJson para construir JSON:
```cpp
DynamicJsonDocument er(64);
er["error"] = "No autorizado";
serializeJson(er, response);             // ✓ correcto
```

---

### PWA muestra versión vieja (cache)

**Síntoma:** Funciones nuevas no disponibles — `typeof wsSend === 'undefined'`

**Causa:** Service Worker tiene el archivo anterior en cache.

**Solución:**
1. F12 → Application → Service Workers → **Dar de baja**
2. F12 → Application → Almacenamiento → **Borrar datos del sitio**
3. Ctrl+Shift+R

---

### Device offline en el login de la PWA

**Síntoma:** `{"error":"Device offline"}` al intentar login

**Causa:** El ESP32 no está conectado al relay.

**Solución:**
1. Verificar en `https://relay/api/rooms` — debe aparecer el deviceId con `deviceOnline: true`
2. En la UI del ESP32 → tab **Relay** → configurar y presionar **CONECTAR**
3. Asegurarse de que el token del ESP32 coincide con `RELAY_SECRET` en Railway

---

### Push rechazado por GitHub

**Síntoma:**
```
error: failed to push some refs
hint: Updates were rejected because the remote contains work
```

**Solución:**
```powershell
git pull origin main --rebase
git push
```

---

### `git push` con rama `master` en vez de `main`

**Causa:** Configuración global de git.

**Solución permanente:**
```powershell
git config --global init.defaultBranch main
```

Para el repo actual:
```powershell
git branch -M master main
git push -u origin main
```

---

## 🇺🇸 Troubleshooting

### ESP32 reboot loop (LoadProhibited)

Use direct global objects — no pointers, no `xTaskCreatePinnedToCore`:
```cpp
WebServer        server(HTTP_PORT);   // ✓ correct
WebSocketsServer webSocket(WS_PORT); // ✓ correct
```

### WebSocket fails from GitHub Pages

Use the Railway relay (`wss://`) instead of direct local connection (`ws://`).

### CORS blocked on relay proxy

Move the OPTIONS handler to the very top of `requestHandler`, before all other path checks.

### PWA shows old version

1. F12 → Application → Service Workers → **Unregister**
2. F12 → Application → Storage → **Clear site data**
3. Ctrl+Shift+R

### Device offline on PWA login

Check `https://relay/api/rooms`. If deviceId is missing, configure the Relay tab in the ESP32 web UI and press **CONECTAR**.
