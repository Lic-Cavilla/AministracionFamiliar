# Finanzas de casa

App instalable (PWA) para cargar ingresos y gastos desde el celular o la PC, con gráficos, presupuesto, cuotas y metas.
Los datos quedan en tu planilla de Google Sheets (pestaña "Respuestas de formulario 1"), con las mismas columnas que ya usás, así tu Dashboard y tu formulario siguen funcionando.

## Qué hay en la carpeta
- `index.html`, `sw.js`, `manifest.webmanifest`, `icon-*.png`: la app.
- `Code.gs`: el backend (Google Apps Script) que conecta la app con tu planilla.

## Paso 0: probar sin instalar nada
Abrí `index.html` con doble click. Funciona en "modo prueba" (los datos quedan solo en ese navegador). Sirve para ver cómo es antes de conectar nada.

## Paso 1: backend (10 minutos)
1. En Google Sheets: Archivo > Crear una copia de tu planilla. **Probá siempre primero en la copia.**
2. En la copia: Extensiones > Apps Script. Borrá lo que haya y pegá el contenido de `Code.gs`.
3. Cambiá `TOKEN` por una clave larga y propia (30 o más caracteres al azar). Anotala.
4. Elegí la función `setup` y tocá Ejecutar. Aceptá los permisos (te va a decir "app no verificada": Configuración avanzada > Ir a... es tu propio script).
   - Agrega las columnas H (ID) e I (QUIEN) a tu pestaña de respuestas y crea las pestañas Presupuesto, Cuotas y Metas.
5. Implementar > Nueva implementación > Tipo: Aplicación web.
   - Ejecutar como: **Yo**. Quién tiene acceso: **Cualquier persona**.
   - Copiá la URL que termina en `/exec`.
6. Cada vez que cambies `Code.gs` hay que hacer Implementar > Administrar implementaciones > editar > Versión nueva.

## Paso 2: publicar la app (para instalarla en el celular)
Chrome solo deja instalar una app si está en una dirección https. Opciones gratuitas:

**Firebase Hosting**
1. `npm install -g firebase-tools` y `firebase login`.
2. En esta carpeta: `firebase init hosting` (carpeta pública: `.`; no es single-page app; no sobrescribir index.html).
3. `firebase deploy`. Te da una dirección https tipo `tu-proyecto.web.app`.

**Netlify Drop** (más simple): entrá a app.netlify.com/drop y arrastrá la carpeta (sin `Code.gs` si querés).

Tené en cuenta que esa dirección es pública. La protege la clave (TOKEN), no la dirección.

## Paso 3: conectar y compartir
1. Abrí la dirección en Chrome del celular > ⚙️ Ajustes: poné tu nombre, el de tu pareja, la URL `/exec` y el TOKEN > Guardar y sincronizar.
2. En Ajustes tocá "Copiar link de configuración" y mandáselo a tu pareja por WhatsApp: al abrirlo queda configurada su app sola.
3. Chrome menú (⋮) > "Instalar app" o "Agregar a pantalla de inicio".

## Cómo se relaciona con tu planilla actual
- Las categorías y las cuentas salen de tu pestaña **Configuración** (columnas A y C desde la fila 5). Para agregar una, agregala ahí.
- Los movimientos que cargues con la app caen en **Respuestas de formulario 1**; los que cargues con tu formulario de Google también aparecen en la app (la app les asigna el ID sola).
- No hace falta "resetear el formulario" cada mes: la app filtra por mes y los saldos por cuenta son acumulados.
- Tu Dashboard sigue sumando todo lo que haya en esa pestaña, como antes.

## Seguridad (leer)
- Quien tenga la URL `/exec` **y** el TOKEN puede leer y escribir tus datos. No los publiques ni los mandes por canales abiertos.
- Si se filtran: cambiá `TOKEN` en `Code.gs`, hacé una versión nueva de la implementación y volvé a configurar las apps.
- Los datos viven en tu Google Drive. La app guarda además una copia en cada dispositivo para funcionar sin internet.

## Límites de esta versión
- No hay transferencias entre cuentas (por ejemplo, retirar efectivo de un cajero): hoy se cargarían como un gasto y un ingreso.
- Si dos personas editan lo mismo sin conexión y sincronizan después, gana el último que sincroniza.
- Las categorías se administran en la planilla, no desde la app.
