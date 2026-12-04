# Proceso de despliegue
1. Fijar versionCode y versionName.
2. Ejecutar pruebas y Lint: `./gradlew test lint`
3. Crear la llave de subida (fuera del repositorio):
   `keytool -genkeypair -v -keystore upload.jks -alias upload -keyalg RSA -keysize 2048 -validity 10000`
4. Generar el paquete firmado en Android Studio (Build > Generate Signed App Bundle / APK) o con `./gradlew bundleRelease` si la firma está configurada.
5. Probar con bundletool: `java -jar bundletool.jar build-apks --bundle=app-release.aab --output=app.apks`
6. Play Console: crear app, ficha, contenido de la aplicación.
7. Prueba interna, prueba cerrada, solicitud de acceso a producción, producción.
8. Revisar Android vitals y reseñas.
