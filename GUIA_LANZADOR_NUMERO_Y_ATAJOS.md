# App JCI Bogotá · Número sobre el ícono y atajos

## Qué cambia

**1. Número sobre el ícono, también con la app cerrada.**
- Cuenta los **avisos sin leer**: las notificaciones que mandan los tableros (resumen diario, hallazgos, soportes, recordatorios…) más los avisos generales de la app.
- Solo cuenta: nunca muestra montos ni textos.
- Antes, el número se actualizaba solo al abrir la app. Ahora sube apenas llega una notificación.
- Baja al marcar los avisos como leídos o al quitarlos.

**2. Atajos al mantener presionado el ícono:** «Tesorería», «Contraloría» y «Avisos».
- «Contraloría» pide la clave si este celular todavía no la tiene.
- Cada tablero sigue validando la cuenta de Google y el rol.

**Por qué el número cuenta avisos y no los pendientes calculados por cada tablero:**
- Los tableros solo entregan datos a quien inicia sesión con su cuenta @jcibogota.org.
- Para contar con la app cerrada, habría que abrir una puerta sin inicio de sesión, y eso va contra la regla de confidencialidad.
- Además, el celular no deja recibir mensajes «silenciosos» que actualicen un número sin mostrar una notificación.

Como las notificaciones de cada tablero ya son lo que cada rol tiene por atender, el número refleja eso.

## Dónde funciona

| | iPhone | Android |
|---|---|---|
| Número sobre el ícono | Sí, con iOS 16.4 o más reciente, la app agregada a la pantalla de inicio y las notificaciones activadas | Depende del celular: casi todos muestran un punto o un número cuando hay notificaciones en la barra (es del sistema, no de la app) |
| Atajos | No (iPhone no los ofrece para apps web) | Sí, al mantener presionado el ícono |

## Pasos

1. Fusiona el PR. GitHub Pages publica la app sola en uno o dos minutos.
2. En el celular, abre la app una vez para que tome la versión nueva.
3. **iPhone:**
   - pide una «Prueba de notificación» desde un tablero y cierra la app;
   - el ícono debe mostrar el número;
   - abre la app, marca como leído, y el número debe desaparecer.
4. **Android:** mantén presionado el ícono de la app y deben aparecer los atajos.
   - Si no aparecen todavía, no hay que hacer nada: Chrome actualiza solo la app instalada cuando cambia el `manifest`. Lo revisa al abrir la app, como mucho una vez al día, y puede tardar uno o dos días.
   - Los miembros no tienen que desinstalar ni reinstalar nada.
   - Solo para verlo de inmediato en una prueba: quita el ícono y vuelve a instalar desde Chrome (no borra datos).
   - *(Corregido el 18-dic-2026: antes esta guía decía que había que reinstalar.)*
   - *(Los atajos cambiaron después: ver `GUIA_ATAJOS_DIRECTOS.md`.)*

**Permisos nuevos:** ninguno. Usa el permiso de notificaciones que ya existe.

## Qué se probó y qué no

- **Probado:**
  - simulación del service worker (4 casos bien): avisos generales más notificaciones, los leídos no cuentan, un celular sin soporte no falla;
  - navegador simulado a 390 px (6 casos bien): el atajo de Tesorería abre el tablero, el de Contraloría pide la clave, «Avisos» guarda el contador, sin desborde y sin errores.
- **No probado** en un celular real. Eso son los pasos 3 y 4.

## Corrección: versión en el pie de página

El PR 28 actualizó la app a la **v25**, pero el pie seguía diciendo «Versión del 28-nov-2026 · v24» porque ese texto estaba escrito a mano. Ahora:

- dice **«Versión del 15-dic-2026 · v25»**;
- si el celular todavía tiene una versión anterior guardada, el pie lo dice: «Versión publicada v25 · este celular tiene v24: cierra la app del todo y ábrela de nuevo».
