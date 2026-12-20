LA CAÑADA HISTÓRICA — PROYECTO ANDROID

Este proyecto contiene un contenedor Android nativo (WebView) que abre la aplicación web incluida localmente. Está preparado para abrirse y compilarse en Android Studio.

IMPORTANTE
No es todavía un APK compilado. En el entorno de creación no está instalado Android SDK ni Gradle, por lo que no es posible producir y probar un APK firmado aquí.

CÓMO GENERAR EL APK
1. Instala Android Studio en una computadora.
2. Abre la carpeta LaCanadaHistoricaAndroid (la carpeta que contiene settings.gradle).
3. Espera a que Gradle sincronice y acepta instalar Android SDK Platform 35 si Android Studio lo solicita.
4. Ve a Build > Build Bundle(s) / APK(s) > Build APK(s).
5. Android Studio generará el APK en app/build/outputs/apk/debug/app-debug.apk.
6. Pasa ese archivo al teléfono Android e instálalo. Si Android pregunta, autoriza instalar apps desde esa fuente.

El APK debug es para pruebas. Para distribuir públicamente, hay que generar un APK firmado desde Build > Generate Signed Bundle / APK.

NOTAS
- La aplicación y los aportes de usuario se guardan localmente en el dispositivo.
- El mapa abre OpenStreetMap y requiere conexión a internet.
- El proyecto es un prototipo; no tiene backend compartido, login ni moderación en la nube.
