# App JCI Bogotá · Atajos directos de Tesorería y Contraloría

## Qué cambia

Al mantener presionado el ícono de la app (Android) aparecen estos 5 atajos, en este orden:

| Atajo | Tablero | Qué abre |
|---|---|---|
| **Mi situación** | Tesorería | La pestaña «Mi situación»: estado de cuenta, pagos, soportes y paz y salvo |
| **Enviar soporte** | Tesorería | Lo mismo, y además baja hasta «Subir un soporte» y deja listo el botón para elegir la foto o el PDF |
| **Avisos** | Lanzador | Los avisos y notificaciones recibidas |
| **Contraloría · Panel** | Contraloría | Inicio › Panel |
| **Mis obligaciones** | Contraloría | Mi espacio › Mis obligaciones |

Los atajos genéricos «Tesorería» y «Contraloría» salen de la lista. Las tarjetas de los dos tableros siguen en la app.

**Por qué este orden:**
- Cada celular muestra una cantidad distinta de atajos. Algunos, como los Xiaomi, muestran solo 3.
- Los 3 primeros son los que sirven a cualquier miembro.
- Los de Contraloría van al final porque los usa una sola persona y piden clave.
- En un celular que muestra solo 3, a Contraloría se entra por su tarjeta en la app.

**Contraloría:**
- Sus atajos siguen pidiendo la clave «Solo Contraloría» si el celular no la tiene.
- Después de escribirla, toca el atajo otra vez.
- Si la cuenta no tiene esa sección (por ejemplo, otro rol), el tablero abre lo de siempre.

**Casos especiales:**
- Una cuenta de cargo (por ejemplo, tesoreria@) no tiene situación personal. Con estos atajos el tablero abre normal y muestra: «Esta cuenta no tiene situación personal».
- Si todos los pagos y gastos de la persona ya tienen soporte o están en revisión, «Enviar soporte» abre «Mi situación» y lo dice.
- El tablero sigue validando la cuenta de Google y el rol. El atajo solo elige qué pestaña abrir; no da acceso a nada nuevo.

**iPhone:** no ofrece atajos para apps web (es una limitación de Apple). Allá se entra por la app y la tarjeta de Tesorería, como hoy.

## Son dos PR

1. **Tesorería** (PR 107): el tablero entiende `?ir=mi` y `?ir=soporte`.
2. **Contraloría** (PR 93): el tablero entiende `?ir=panel` y `?ir=obl`.
3. **Lanzador** (PR 30, 31 y el del orden): los atajos y la versión **v28**.

No importa el orden: si el lanzador se publica primero, los atajos abren cada tablero normal hasta que este se publique.

## Pasos

1. Fusiona los PR de **Tesorería** y **Contraloría**. Espera que cada publicación termine en verde (crea la versión y la despliega sola).
2. Fusiona el PR del **lanzador**. GitHub Pages lo publica en uno o dos minutos.
3. En el celular Android, abre la app una vez y revisa el pie de página: debe decir **«Versión del 18-dic-2026 · v28»**. Si dice otra, cierra la app del todo y ábrela de nuevo.
4. Mantén presionado el ícono: deben aparecer los 5 atajos.
   - Si todavía salen los atajos anteriores, no hay que hacer nada: Chrome actualiza solo la app instalada. Revisa el `manifest` cuando se abre la app (como mucho una vez al día) y, si cambió, la actualiza sin preguntar. Puede tardar uno o dos días, y a veces Android espera a que el celular esté en Wi-Fi o cargando.
   - **Los miembros no tienen que desinstalar ni reinstalar nada.** Quien instale la app desde hoy la recibe ya con los atajos nuevos.
   - Solo si quieres verlo de inmediato para probar: quita el ícono y vuelve a instalar la app desde Chrome. Eso no borra la clave de Contraloría, los avisos leídos ni las notificaciones, porque esos datos son de Chrome y no del ícono.
   - **No borres los datos del sitio:** eso sí borra la clave de Contraloría, los avisos leídos y el registro de notificaciones. Borrar solo la caché no hace daño, pero tampoco cambia los atajos.
5. Prueba con una cuenta de miembro:
   - «Mi situación» abre esa pestaña.
   - «Enviar soporte» baja hasta «Subir un soporte».
6. Prueba con tu cuenta de Contraloría:
   - «Contraloría · Panel» abre Inicio › Panel.
   - «Mis obligaciones» abre Mi espacio › Mis obligaciones.

**Permisos nuevos:** ninguno.

## Qué se probó y qué no

- **Probado en un navegador simulado a 390 px, sin desborde y sin errores:**
  - **Lanzador (11 casos):**
    - los atajos pasan `ir=mi` e `ir=soporte` a Tesorería, e `ir=panel` e `ir=obl` a Contraloría;
    - un valor que no es de ese tablero no se pasa;
    - sin la clave, Contraloría la pide.
  - **Contraloría (4 casos):** `panel` elige Inicio › Panel, `obl` elige Mi espacio › Mis obligaciones; un valor desconocido o ninguno deja todo igual que antes.
  - **Tesorería (6 casos):**
    - «soporte» abre Mi situación con el selector de archivo listo;
    - «mi» abre Mi situación;
    - una cuenta sin perfil recibe el aviso;
    - sin pendientes de soporte, avisa;
    - sin atajo, el tablero se comporta igual que antes;
    - un valor desconocido se ignora.
- **No probado** en un celular real ni con los tableros publicados: eso son los pasos 3 a 6.
