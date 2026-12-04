# Rokola Digital: app para celulares

Una app instalable (PWA) que abre la rocola del local escaneando el código QR de la pantalla del reproductor.
Sirve aunque cambie la IP del PC servidor: se vuelve a escanear el QR y listo.

- Se instala desde el navegador (Android: "Instalar app"; iPhone: Compartir → "Agregar a inicio").
- Abre la cámara y lee el QR del monitor. En Android usa el lector del navegador; en iPhone, jsQR desde jsDelivr.
- Recuerda las últimas rocolas usadas.
- Solo abre direcciones de redes locales (192.168.x.x, 10.x.x.x, 172.16–31.x.x, .local). Un QR de otro sitio se rechaza.
- Funciona sin internet una vez instalada; para llegar a la rocola basta el Wi-Fi del local.
- No envía datos a ningún lado: guarda las direcciones solo en el celular.

## Publicar en GitHub Pages (gratis)

1. Entra a https://github.com y crea un repositorio público, por ejemplo `rokola`.
2. En el repositorio: **Add file → Upload files**. Arrastra TODOS los archivos de esta carpeta: `index.html`, `manifest.webmanifest`, `sw.js`, los `.png` y `.nojekyll`. Luego **Commit changes**.
3. **Settings → Pages**. En *Branch* elige `main` y la carpeta `/ (root)`, y guarda.
4. En uno o dos minutos la app queda en `https://TU-USUARIO.github.io/rokola/`.

Abre esa dirección en el celular, instálala y escanea el QR de la pantalla de la rocola.

## Enlace directo

`https://TU-USUARIO.github.io/rokola/?s=192.168.1.20:6595` guarda esa rocola y la abre de inmediato.

## Actualizar

Si cambias algún archivo, súbelo de nuevo y aumenta la versión en `sw.js` (por ejemplo `rokola-v2` → `rokola-v3`) para que los celulares descarguen la nueva versión.
