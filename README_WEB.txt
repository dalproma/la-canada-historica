LA CAÑADA HISTÓRICA — PROTOTIPO ANDROID INSTALABLE (PWA)

QUÉ INCLUYE
- Sitio adaptable a teléfonos.
- Secciones de historia, parroquias, tradiciones, personajes y patrimonio.
- Formulario para registrar aportes.
- Panel local para revisar y borrar aportes.
- Exportación de aportes a JSON.
- Caché para uso sin conexión después de la primera carga.

IMPORTANTE: LIMITACIONES DE ESTA VERSIÓN
Esta es una primera versión funcional que se puede instalar como aplicación web progresiva (PWA).
Los aportes se guardan solo en el navegador/dispositivo donde se escriben. No existe todavía
sincronización entre usuarios, cuentas, moderación remota, ni base de datos en la nube.
El panel de administración local NO es seguro para uso público.
El mapa abre OpenStreetMap en el navegador; todavía no hay mapa integrado con pines verificados.
Las fichas históricas son un borrador y deben verificarse con fuentes documentales y habitantes.

CÓMO PROBAR EN UN TELÉFONO
1. Publica el contenido de esta carpeta en un hosting HTTPS (por ejemplo, un hosting estático).
2. Abre la dirección desde Chrome en Android.
3. Menú de Chrome > "Instalar aplicación" o "Añadir a pantalla principal".
4. Abre la aplicación desde el icono creado.

PARA GENERAR UN APK NATIVO
Este paquete aún no es un APK. Para generar APK se recomienda una siguiente fase con
Capacitor o React Native y configurar firma, iconos, permisos y pruebas en Android.

SIGUIENTE FASE RECOMENDADA
- Backend Supabase: base de datos, almacenamiento de imágenes y autenticación.
- Rol de administrador y moderación antes de publicar.
- Mapa con coordenadas verificadas para cada parroquia y sitio.
- Carga de fotos/documentos con autorización de quien los aporta.
- Fuentes y bibliografía para cada ficha histórica.
