# Calculadora Científica

Calculadora científica instalable (PWA). Una vez instalada funciona sin internet.
Tiene 8 diseños, 4 tipos de pantalla, 3 marcos, intro al abrir e historial de cuentas. Se cambian desde el botón de ajustes (arriba a la derecha). Se guardan solos en el dispositivo.

## Probarla en tu PC
- Doble clic en `index.html`. Anda, pero así no se puede instalar.
- Con VS Code: instalá la extensión **Live Server**, click derecho en `index.html` y **Open with Live Server**.

## Lanzarla al público (gratis)
1. **Netlify**: entrá a app.netlify.com/drop y arrastrá esta carpeta. Te da una dirección https al instante.
   Alternativas: GitHub Pages, Cloudflare Pages o Vercel.
2. Opcional: conectá un dominio propio desde el panel del servicio (por ejemplo calculadora.tudominio.com).
3. Compartí el link. Cada persona la abre y la instala desde su navegador.

## Importante al publicar
- En **Netlify Drop** el sitio es temporal hasta que lo reclames: creá una cuenta gratis y reclamalo, si no se borra.
- Netlify puede mostrar un cartel "Powered by Netlify" en los proyectos nuevos del plan gratis. Se apaga en Project configuration > General (según el plan). Si no se puede, usá **GitHub Pages** o **Cloudflare Pages**.
- Cuando la gente instala la app, se abre a pantalla completa, sin barra del navegador.

## Instalar
- **Android y tablet Android (Chrome)**: botón **Instalar app** en Ajustes, o menú de tres puntos > Instalar app.
- **iPhone y iPad (Safari)**: Compartir > Agregar a pantalla de inicio.
- **PC (Chrome o Edge)**: ícono de instalar en la barra de direcciones.
- **Mac (Safari 17+)**: Archivo > Agregar al Dock.

## Play Store y App Store
- **PWABuilder** (pwabuilder.com): pegás tu dirección https y descarga los paquetes para Android, iOS y Windows.
- Play Store: cuenta de Google Play (pago único de USD 25).
- App Store: Mac con Xcode y cuenta de Apple Developer (USD 99 por año). Apple puede rechazar apps que son solo una web envuelta, así que conviene sumar funciones propias.
- Las tiendas piden una política de privacidad. Esta app no recolecta datos: solo guarda tus ajustes en tu propio dispositivo.

## Archivos
- `index.html`: la calculadora completa
- `manifest.json`: nombre, colores e íconos
- `sw.js`: guarda todo para que ande sin conexión
- `icons/`: íconos para cada plataforma (`icon-1024.png` es el de alta resolución para las tiendas)
