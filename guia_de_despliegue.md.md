# Cómo generar la aplicación (Builds)

Aquí explico cómo convertir el código fuente de **Bar Paco** en archivos instalables para usar en móviles, ordenadores o web.

## 1. Versión para Móvil (Android)
Para crear el archivo `.apk` que se instala en los teléfonos:

1.  Abre la terminal en la carpeta del proyecto.
2.  Escribe: `flutter build apk --release`
3.  Espera unos minutos a que termine.
4.  Busca el archivo en: `build/app/outputs/flutter-apk/app-release.apk`
5.  Envíate ese archivo por correo o cable al móvil e instálalo.

## 2. Versión para Página Web
Para crear los archivos que se suben a un servidor:

1.  Escribe en la terminal: `flutter build web`
2.  Ve a la carpeta `build/web`.
3.  Todo lo que hay dentro de esa carpeta es tu página web lista para subir a cualquier hosting.

## 3. Versión para Windows
Para crear el ejecutable `.exe` para PC:

1.  Escribe: `flutter build windows`
2.  Ve a `build/windows/runner/release/`.
3.  Ahí verás el archivo `bar_paco.exe` junto con otras carpetas necesarias.

> **Nota:** Recuerda tener instalado Flutter 3.0 o superior para que estos comandos funcionen.