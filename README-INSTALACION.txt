LEONIDA EXPLORER v9 · PROYECTO ANDROID

Este ZIP contiene el proyecto fuente Android Studio, no un APK ya compilado.

1. Descomprime el ZIP.
2. Abre la carpeta LeonidaExplorer-Android-v9 desde Android Studio.
3. Espera la sincronización de Gradle y descarga las dependencias necesarias.
4. Conecta un dispositivo Android o inicia un emulador.
5. Ejecuta la configuración app.

Requisitos: Android Studio compatible con Android Gradle Plugin 8.7.3, JDK 17 y Android SDK Platform 35. El proyecto requiere Internet para descargar cartografía, catálogo y biblioteca Leaflet desde sus fuentes externas. El almacenamiento local conserva el progreso y recursos visitados.

La aplicación usa una WebView adaptable y los mismos archivos que la versión web. Para distribuir un APK firmado, debe generarse desde Android Studio con Build > Generate Signed Bundle / APK.
