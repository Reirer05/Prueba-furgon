# Furgón escolar · versión 3 (prototipo)

App web instalable (PWA) para el conductor de un furgón escolar y los apoderados.
Los datos del conductor (niños, apoderados, pagos) se guardan **solo en su teléfono**.
La ubicación en vivo viaja **cifrada** por ntfy.sh, un servicio público de mensajes que no puede leerla.

## Qué incluye

- **Viaje:** ruta recomendada por calles reales, partiendo donde está el conductor. Cada niño se recoge antes de dejarlo. Cada niño puede tener su propio punto de recogida y de bajada. Hay modo **Ida** y **Vuelta**. Al iniciar el viaje la ubicación se comparte en vivo; al detenerlo se deja de compartir.
- **Apoderados:** cada uno ve **solo** su casa, el colegio de su hijo y el furgón. El furgón aparece únicamente mientras hay un viaje iniciado. Cada niño tiene su propio código y su propia llave: un apoderado no puede ver los datos de otro niño.
- **Niños y lugares:** al crear un niño se asigna su apoderado, su dirección de recogida y su dirección de bajada. Casas, colegios y otros puntos se guardan como "lugares".
- **Pagos (con PIN de 4 números):**
  - precio por niño, ajustable;
  - descuento según cuántos niños tiene cada apoderado;
  - fecha de cobro por apoderado, después de la cual la deuda se actualiza sola cada mes;
  - lectura del Gmail del conductor en **solo lectura**, con el texto "Se recibió un pago del apoderado: …, por el monto: …, en la fecha: …";
  - confirmación **manual** de cada pago: nunca se salda una deuda de forma automática.

---

## Cómo subirlo a GitHub (paso a paso, desde el navegador)

Tu sitio ya existe en **https://reirer05.github.io/Prueba-furgon/**. Solo hay que reemplazar archivos.

1. Descomprime el archivo `furgon-v3-github.zip` en tu computador. Verás esta carpeta:
   ```
   index.html
   manifest.webmanifest
   sw.js
   README.md
   .nojekyll        (puede no verse: es un archivo oculto, no pasa nada)
   icons/           (6 imágenes)
   ```
2. Entra a **github.com/Reirer05/Prueba-furgon**.
3. Toca **Add file → Upload files**.
4. Abre la carpeta descomprimida, selecciona **lo que está dentro** (los archivos y la carpeta `icons`) y arrástralo a la página.
   - **No** arrastres la carpeta que los contiene, porque quedaría todo dentro de una subcarpeta.
   - **No** subas el `.zip`: GitHub Pages no lo abre.
5. GitHub avisa que algunos archivos ya existen y los **reemplaza**. Eso es lo correcto.
6. Abajo, en *Commit changes*, escribe un mensaje como `Versión 3` y toca **Commit changes**.
7. Espera **1 a 3 minutos**. En la pestaña **Actions** verás un círculo amarillo; cuando se ponga verde ✓, el sitio está actualizado.
8. Abre https://reirer05.github.io/Prueba-furgon/ en el teléfono. Si todavía ves la versión anterior, cierra la app o la pestaña y ábrela de nuevo: la primera vez descarga la versión nueva y la segunda ya la muestra.

**Opcional:** la carpeta `completa/` del repositorio es la versión antigua de demostración. Puedes dejarla o borrarla: abre `completa/index.html`, toca **⋯ → Delete file** y luego **Commit changes**.

**Para publicar cambios en el futuro:** sube el `index.html` nuevo y en `sw.js` cambia `furgon-v3` por `furgon-v4` (y así sucesivamente), para que los teléfonos descarguen la versión nueva.

**Errores comunes:**

- **Sale 404:** revisa en **Settings → Pages** que diga *Deploy from a branch*, rama `main`, carpeta `/ (root)`, y que `index.html` esté en la raíz del repositorio, no dentro de otra carpeta.
- **El repositorio debe ser público:** en el plan gratis, GitHub Pages solo funciona con repositorios públicos.
- **No subas** nada con contraseñas ni datos reales de los niños. La app no los necesita en GitHub: los datos viven en cada teléfono.

---

## Conectar el Gmail del conductor (solo lectura)

Esto se hace **una sola vez** y solo funciona en la versión web, abierta en Chrome o Safari. Google no permite iniciar sesión dentro de la app APK; ahí se puede pegar el texto del correo a mano.

1. Entra a **console.cloud.google.com** con la cuenta de Gmail del conductor y crea un proyecto, por ejemplo `furgon`.
2. **APIs y servicios → Biblioteca**: busca **Gmail API** y toca **Habilitar**.
3. **APIs y servicios → Pantalla de consentimiento de OAuth**:
   - tipo **Externo**;
   - nombre de la app `Furgón escolar`;
   - tu correo como contacto;
   - en **Usuarios de prueba**, agrega el Gmail del conductor.
   - Déjala en modo **Prueba**: no hace falta publicarla.
4. **APIs y servicios → Credenciales → Crear credenciales → ID de cliente de OAuth**:
   - tipo **Aplicación web**;
   - en **Orígenes de JavaScript autorizados** agrega `https://reirer05.github.io`;
   - toca **Crear** y copia el **ID de cliente** (termina en `.apps.googleusercontent.com`).
5. En la app: **Pagos → Correo del conductor**. Pega el ID y toca **Guardar**. Luego toca **Revisar correo ahora**.
   - Google muestra una advertencia de "app no verificada". Es normal en modo prueba: toca *Continuar*.
   - Acepta el permiso **"Ver tus mensajes de correo electrónico"**. Es solo lectura: la app no puede enviar, borrar ni modificar correos.

La app busca correos de los últimos 60 días con palabras como "transferencia", "abono" o "comprobante". Lee el monto y el nombre de quien pagó, y los deja en **"Pagos recibidos por confirmar"**. Tú eliges a qué apoderado corresponde cada uno y tocas **Confirmar pago**. Solo entonces se descuenta de la deuda.

El permiso de Google dura una hora y no se guarda en el teléfono: después de ese tiempo, Google lo vuelve a pedir con un toque.

---

## Instalar en el teléfono

- **iPhone:** abre la dirección en **Safari**, toca **Compartir** y luego **Agregar a inicio**.
- **Android:** abre la dirección en **Chrome** y toca **Instalar**, o el menú ⋮ → **Agregar a la pantalla principal**. También puedes usar el APK.

## Limitaciones de este prototipo

- Los datos del conductor están solo en su teléfono. Si borra los datos del navegador o desinstala la app, se pierden, y no hay respaldo.
- El PIN de Pagos evita que un ayudante vea los cobros en la app, pero no es una protección contra alguien con conocimientos técnicos que tenga el teléfono.
- ntfy.sh es un servicio gratuito y público, con límites de uso. Para un uso real con muchos furgones conviene un servidor propio.
- La lectura de correos reconoce los formatos más comunes de los bancos chilenos. Si un banco no se reconoce, pega el correo a mano.
