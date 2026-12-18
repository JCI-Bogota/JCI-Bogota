# App JCI Bogotá · Atajos directos de Tesorería y Contraloría

## Qué cambia

Al mantener presionado el ícono de la app (Android) aparecen estos 5 atajos, en este orden:

| Atajo | Tablero | Qué abre |
|---|---|---|
| **Mi situación** | Tesorería | La pestaña «Mi situación»: estado de cuenta, pagos, soportes y paz y salvo |
| **Enviar soporte** | Tesorería | Lo mismo, y además baja hasta «Subir un soporte» y deja listo el botón para elegir la foto o el PDF |
| **Contraloría · Panel** | Contraloría | Inicio › Panel |
| **Mis obligaciones** | Contraloría | Mi espacio › Mis obligaciones |
| **Avisos** | Lanzador | Los avisos y notificaciones recibidas |

Los atajos genéricos «Tesorería» y «Contraloría» salen de la lista, porque Android muestra entre 4 y 5. Las tarjetas de los dos tableros siguen en la app.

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
3. **Lanzador** (PR 30): los atajos y la versión **v26**.

No importa el orden: si el lanzador se publica primero, los atajos abren cada tablero normal hasta que este se publique.

## Pasos

1. Fusiona los PR de **Tesorería** y **Contraloría**. Espera que cada publicación termine en verde (crea la versión y la despliega sola).
2. Fusiona el PR del **lanzador**. GitHub Pages lo publica en uno o dos minutos.
3. En el celular Android, abre la app una vez y revisa el pie de página: debe decir **«Versión del 18-dic-2026 · v26»**. Si dice otra, cierra la app del todo y ábrela de nuevo.
4. Mantén presionado el ícono: deben aparecer los 5 atajos.
   - Si no aparecen: quita la app de la pantalla de inicio y vuelve a instalarla desde Chrome. Android lee los atajos al instalar.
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
