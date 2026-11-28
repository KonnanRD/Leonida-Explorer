LEONIDA EXPLORER — PAQUETE ANDROID v10 (PREPARADO PARA COMPILACIÓN)

QUÉ INCLUYE
- Proyecto Android nativo contenedor WebView.
- Interfaz web de atlas móvil, buscador, filtros, progreso, favoritos y marcadores.
- Flujo de compilación gratuito mediante GitHub Actions para repositorios públicos.
- Guía de instalación y uso sin conexión.

CÓMO OBTENER EL APK GRATIS
1. Descarga y descomprime este ZIP.
2. Entra en la carpeta LeonidaExplorer-Android-v10.
3. En GitHub crea un repositorio público vacío.
4. Sube al nivel raíz del repositorio TODO el contenido de esa carpeta (incluidos app, .github, build.gradle y settings.gradle). No subas el ZIP como un único archivo ni dejes una carpeta extra envolviendo el proyecto.
5. En GitHub abre Actions y selecciona “Build Leonida Explorer APK”.
6. Pulsa “Run workflow”. Cuando termine correctamente, abre la ejecución y descarga el artefacto “Leonida-Explorer-debug-apk”.
7. Descomprime el artefacto y encontrarás app-debug.apk. Pásalo al móvil Android e instálalo permitiendo la instalación desde esa fuente.

La compilación usa GitHub Actions. En repositorios públicos, los runners estándar de GitHub Actions son gratuitos según las condiciones vigentes de GitHub. El artefacto se conserva 30 días.

MAPA SIN CONEXIÓN
- La primera carga requiere Internet.
- En la app, abre “Capas y datos”.
- Mueve y amplía el mapa a la zona que quieras guardar.
- Elige el nivel de detalle, calcula la descarga y pulsa “Descargar zona”.
- La descarga guarda las teselas de la vista actual al nivel elegido y estilo seleccionado.
- No descarga toda Leonida automáticamente. Repite por las zonas que quieras conservar.
- Leaflet sigue cargándose desde CDN; por tanto, el funcionamiento completamente offline no está garantizado.

IMPORTANTE SOBRE EL ESTADO
Este paquete contiene el proyecto fuente, NO un APK ya compilado.
No se ha podido ejecutar una compilación Android en este entorno ni probar la instalación en un teléfono. El APK de Actions será una compilación debug para pruebas, no una versión firmada para publicar en Google Play.

DATOS Y LICENCIA
La cartografía se basa en Open GTA 6 Map (fbritoferreira), con atribución CC BY 4.0 indicada dentro de la app. No es una exportación de GTABase ni un producto oficial de Rockstar Games.
