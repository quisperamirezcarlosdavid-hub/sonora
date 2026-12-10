# Sonora — Reproductor de música para Android

App minimalista para escuchar en tu celular la música que ya tienes guardada (MP3, M4A, AAC, OGG, OPUS, WAV, FLAC).

## Funciones
- Agregar canciones del celular (puedes seleccionar varias a la vez).
- Lee título, artista y portada del archivo (etiquetas ID3 de los MP3).
- Las canciones se quedan guardadas dentro de la app: no hay que agregarlas otra vez.
- Reproducir / pausar, anterior, siguiente, barra para adelantar, volumen.
- Modo aleatorio y repetir (toda la lista o una canción).
- Favoritas ♥, búsqueda por canción o artista, orden A→Z o recientes.
- Barras de música de fondo que se mueven con el sonido real de la canción.
- El color de acento se toma de la portada de cada canción.
- Controles en la notificación y en la pantalla bloqueada.
- Recuerda la última canción y tus ajustes.

## Estructura
```
sonora/
├── www/index.html              ← la app (diseño + lógica)
├── capacitor.config.json       ← nombre e id de la app
├── package.json                ← dependencias (Capacitor)
├── android/                    ← proyecto Android nativo
└── .github/workflows/build-apk.yml  ← compila la APK en GitHub
```

## Opción A: sacar la APK con GitHub (sin instalar nada)
1. Crea una cuenta en github.com (si no tienes) y crea un repositorio nuevo, por ejemplo `sonora`.
2. En el repositorio, toca **Add file → Upload files** y arrastra TODO el contenido de esta carpeta
   (incluida la carpeta oculta `.github`). Si el navegador no sube la carpeta `.github`,
   créala a mano: **Add file → Create new file** y escribe el nombre
   `.github/workflows/build-apk.yml`, luego pega el contenido de ese archivo.
3. Toca **Commit changes**.
4. Entra a la pestaña **Actions**: verás "Compilar APK" trabajando (tarda unos 4–6 minutos).
5. Cuando tenga el check verde ✅, ve a **Releases** (columna derecha de la página principal del repositorio)
   y descarga **Sonora.apk**.

## Opción B: con Android Studio en tu laptop
1. Instala Node.js 24 y Android Studio.
2. En la carpeta del proyecto ejecuta:
   ```
   npm install
   npx cap sync android
   npx cap open android
   ```
3. En Android Studio: **Build → Generate App Bundles or APKs → Build APK(s)**.
4. La APK queda en `android/app/build/outputs/apk/debug/app-debug.apk`.

## Instalar en el celular
1. Pasa `Sonora.apk` al celular (WhatsApp, Drive, cable…) o descárgala directo desde el celular.
2. Ábrela. Android te pedirá permitir **instalar apps de origen desconocido** para esa app (Chrome, Archivos…): actívalo.
3. Toca **Instalar**. Si aparece Play Protect, elige **Instalar de todas formas** (pasa con toda app que no viene de Play Store).

## Cambiar algo
- Diseño o funciones: edita `www/index.html`, súbelo de nuevo a GitHub y se compila una APK nueva sola.
- Nombre de la app: `capacitor.config.json` (`appName`) y `android/app/src/main/res/values/strings.xml`.

## Notas
- Las canciones se copian dentro de la app; ocupan espacio igual que el archivo original.
  Quitar una canción de Sonora no la borra de tu celular.
- La APK es de tipo *debug*: sirve para instalar y usar normalmente; para subirla a Play Store
  habría que firmarla en modo *release*.
