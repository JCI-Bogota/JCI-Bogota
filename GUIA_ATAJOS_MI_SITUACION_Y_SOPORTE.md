# App JCI Bogotá · Atajos «Mi situación» y «Enviar soporte»

## Qué cambia

Al mantener presionado el ícono de la app (Android) aparecen dos atajos nuevos, primeros en la lista:

| Atajo | Qué abre |
|---|---|
| **Mi situación** | Tesorería directo en la pestaña «Mi situación»: estado de cuenta, pagos, soportes y paz y salvo |
| **Enviar soporte** | Lo mismo, y además baja hasta «Subir un soporte» y deja listo el botón para elegir la foto o el PDF |

El orden queda así: Mi situación, Enviar soporte, Tesorería, Avisos y Contraloría. Algunos celulares muestran solo los primeros 4; por eso Contraloría, que usa una sola persona, va al final.

**Casos especiales:**
- Una cuenta de cargo (por ejemplo, tesoreria@) no tiene situación personal. Con estos atajos el tablero abre normal y muestra: «Esta cuenta no tiene situación personal».
- Si todos los pagos y gastos de la persona ya tienen soporte o están en revisión, «Enviar soporte» abre «Mi situación» y lo dice.
- El tablero sigue validando la cuenta de Google y el rol. El atajo solo elige qué pestaña abrir; no da acceso a nada nuevo.

**iPhone:** no ofrece atajos para apps web (es una limitación de Apple). Allá se entra por la app y la tarjeta de Tesorería, como hoy.

## Son dos PR

1. **Tesorería** (JCI-Bogota-tesoreria): el tablero entiende `?ir=mi` y `?ir=soporte`.
2. **Lanzador** (JCI-Bogota): los dos atajos y la versión **v26**.

No importa el orden: si el lanzador se publica primero, los atajos abren Tesorería normal hasta que se publique el tablero.

## Pasos

1. Fusiona el PR de **Tesorería**. Espera que la publicación termine en verde (crea la versión y la despliega sola).
2. Fusiona el PR del **lanzador**. GitHub Pages lo publica en uno o dos minutos.
3. En el celular Android, abre la app una vez y revisa el pie de página: debe decir **«Versión del 18-dic-2026 · v26»**. Si dice otra, cierra la app del todo y ábrela de nuevo.
4. Mantén presionado el ícono: deben aparecer «Mi situación» y «Enviar soporte».
   - Si no aparecen: quita la app de la pantalla de inicio y vuelve a instalarla desde Chrome. Android lee los atajos al instalar.
5. Prueba con una cuenta de miembro:
   - «Mi situación» abre esa pestaña.
   - «Enviar soporte» baja hasta «Subir un soporte».

**Permisos nuevos:** ninguno.

## Qué se probó y qué no

- **Probado en un navegador simulado a 390 px, sin desborde y sin errores:**
  - **Lanzador (5 casos):**
    - los atajos pasan `ir=mi` e `ir=soporte` a Tesorería;
    - un valor desconocido no se pasa;
    - el atajo de Contraloría sigue pidiendo la clave.
  - **Tablero (6 casos):**
    - «soporte» abre Mi situación con el selector de archivo listo;
    - «mi» abre Mi situación;
    - una cuenta sin perfil recibe el aviso;
    - sin pendientes de soporte, avisa;
    - sin atajo, el tablero se comporta igual que antes;
    - un valor desconocido se ignora.
- **No probado** en un celular real ni con el tablero publicado: eso son los pasos 3 a 5.
