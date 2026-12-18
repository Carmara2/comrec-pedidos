# Seguridad: clave de acceso al Apps Script

La app llama a un Google Apps Script cuya dirección (`/exec`) está en `index.html`.
Como el repositorio es público, cualquiera puede verla. Sin una clave, cualquiera
podría leer o modificar los pedidos y entregas de la hoja de Google.

Desde esta versión, la app envía en cada llamada un parámetro `key` con una clave
que **no está en el código**: se pide una vez en cada móvil u ordenador y se guarda
en ese navegador. Falta que el Apps Script la compruebe.

## Pasos para activarla (unos 5 minutos)

1. **Elige una clave larga** (por ejemplo, 20 o más letras y números al azar).
   No la escribas en ningún archivo del repositorio.
2. En el editor del Apps Script: **Configuración del proyecto (⚙️) → Propiedades del
   script → Añadir propiedad**. Nombre: `API_KEY`. Valor: tu clave.
3. Añade estas líneas **al principio** de la función `doGet(e)` y la función
   `responderJsonp_` al final del archivo:

   ```javascript
   function doGet(e) {
     // ── Clave de acceso ──
     const clave = PropertiesService.getScriptProperties().getProperty('API_KEY');
     if (!clave || !e || !e.parameter || e.parameter.key !== clave) {
       return responderJsonp_(e, { ok: false, error: 'unauthorized' });
     }
     // ... aquí sigue el código que ya tenías ...
   }

   function responderJsonp_(e, obj) {
     const cb = e && e.parameter && e.parameter.callback;
     const json = JSON.stringify(obj);
     if (cb && /^[A-Za-z0-9_]+$/.test(cb)) {
       return ContentService.createTextOutput(cb + '(' + json + ')')
         .setMimeType(ContentService.MimeType.JAVASCRIPT);
     }
     return ContentService.createTextOutput(json)
       .setMimeType(ContentService.MimeType.JSON);
   }
   ```

   Si el script también tiene `doPost(e)`, pon la misma comprobación al principio.
4. **Implementar → Gestionar implementaciones → ✏️ Editar → Versión: Nueva versión →
   Implementar.** Así la dirección `/exec` no cambia y no hay que tocar la app.
5. Abre la app: te pedirá la clave una vez. Haz lo mismo en cada dispositivo.

## Notas

- El orden importa poco: la app nueva funciona con el script antiguo (simplemente
  envía un parámetro que se ignora). La protección empieza al hacer el paso 4.
- Si la clave es incorrecta, la app vuelve a pedirla. Para cambiarla en todos los
  dispositivos, cambia la propiedad `API_KEY`: cada uno la pedirá de nuevo.
- Si una escritura se rechaza por la clave, no se pierde: queda en cola y la barra
  superior muestra «🔒 Clave incorrecta: cambios sin guardar».
