# Gastos de viaje

App para dividir gastos de un viaje en grupo, tipo Splitwise, con una diferencia clave:
**cada moneda se netea por separado y nunca se convierte**. El resultado es del tipo
"Juan le paga 500 CNY a Pedro" y "Marcos le paga 50 USD a Juan".

- URL: https://marcoskatz-cmd.github.io/apps/viaje/
- Por ahora hay **un solo viaje** (id fijo `VIAJE` en `index.html`): todos ven lo mismo, se abra desde el link o desde el ícono de la pantalla de inicio. La primera persona que abre la app lo arma. Para un viaje nuevo, cambiar `VIAJE` por otro id aleatorio de 22 caracteres.
- Sin cuentas: quien tiene el link puede ver y cargar.
- Funciona sin señal: lo cargado queda en el celular y se sube cuando vuelve la conexión.
- Instalable en el celular (Agregar a pantalla de inicio).
- No figura en el menú de Apps INGECO: es personal.

## Archivos

| Archivo | Qué es |
|---|---|
| `index.html` | Toda la app (pantallas, carga, sincronización) |
| `logic.js` | Cálculo de saldos y transferencias por moneda (sin pantalla) |
| `logic.test.js` | Tests: `node --test viaje/logic.test.js` |
| `backend.gs` | Servidor en Google Apps Script que guarda todo en una planilla |
| `sw.js`, `manifest.json` | Para que funcione offline y se pueda instalar |

## Servidor (Apps Script + planilla, publicado con clasp)

| Qué | Dónde |
|---|---|
| Planilla | "Gastos de viaje — datos", id `1FgNO-g5-JjBNJJ4w1pfArniqXZ1XwKJyp70ckH5G_7s` |
| Script (independiente, como Combustible) | "Gastos de viaje", scriptId `1BpfKEA5Oi9uuS6wIqUEt-KdnUevKnRsXhAmdumMmSu7PNvmTn_EkPpPr` |
| Implementación | `AKfycbyMR59LmltIUGj6HjplaXPKolizjRWmY38M-I3pVGCIyMwXKTliMiHuC1fxwZZdKlGjVg` |

`backend.gs` es el `Code.js` del proyecto clasp. Para actualizar sin cambiar la URL:

```bash
clasp push -f
clasp redeploy AKfycbyMR59LmltIUGj6HjplaXPKolizjRWmY38M-I3pVGCIyMwXKTliMiHuC1fxwZZdKlGjVg -d "descripción"
```

Puesta en marcha (una sola vez): en el editor del script elegir `setup` y tocar **Ejecutar**, aceptando los permisos
("app no verificada" → Avanzado → Ir a…). Hasta que el dueño autoriza, Apps Script responde "Access Denied" a todos.
El script queda privado, como Expedientes: no hace falta compartirlo.

## Cómo se usa

1. Crear el viaje con las personas y las monedas (CNY, USD, ARS por defecto).
2. Viaje → Compartir link, y mandarlo al grupo por WhatsApp. Cada uno elige quién es.
3. Cargar gastos: monto, moneda, quién pagó y entre quiénes (partes iguales).
4. Saldos muestra las transferencias mínimas por moneda, neteando entre todos (si Ana le debe a Beto y Beto a Caro,
   paga Ana directo a Caro). Es el mínimo exacto hasta 16 personas con saldo en esa moneda. "Ya pagó" registra el pago y lo descuenta.
5. Opcional: Saldos → "Pasar una moneda a otra" pasa los saldos de **una** moneda a otra (ej. 1 USD = 6,53 CNY;
   ⇄ da vuelta la forma de escribir el cambio). Las demás monedas no se tocan; se puede repetir con otra y deshacer cada una.
5. En el resumen por persona (Pagó / Le tocaba / Saldo), tocar una fila muestra el detalle: qué gastos pagó,
   su parte de cada gasto, los pagos entre ustedes, las conversiones y la cuenta que da el saldo (`detail()` en `logic.js`).

Para viajar a China: abrir el link e instalar la app en cada celular **antes de salir**.
Así queda guardada y funciona aunque allá no cargue GitHub.

## Seguridad

El link del viaje es la única llave. Tiene 22 caracteres aleatorios, así que no se adivina,
pero cualquiera que lo reciba puede ver y cargar gastos de ese viaje.

## Servidor actual (nov-2026)

- Planilla: "Gastos de viaje — datos" (Drive de marcoskatz@grupoingeco.com.ar), id `1FgNO-g5-JjBNJJ4w1pfArniqXZ1XwKJyp70ckH5G_7s`.
- Script vinculado: id `14TTZVg1jdly5s9rPueXnTlur5hAohzg6gIPB-KCN_wJMigCv7KdI_hzI`, publicado con clasp.
- Para actualizar sin cambiar la URL: `clasp push` y luego `clasp create-deployment -i <deploymentId>` sobre la implementación existente.
