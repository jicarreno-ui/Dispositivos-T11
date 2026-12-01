# Dispositivos — Taller 11
Proyecto de referencia con apoyo de IA. Revisar, ejecutar y comprender antes de entregar.

Extrae el ZIP y abre la carpeta que contiene settings.gradle.kts. Incluye Gradle Wrapper.

Para probar reciclaje: en MainActivity cambia pruebaReciclaje a true, ejecuta, filtra Logcat por tag:DispositivoAdapter y desplaza las 24 filas. Después vuelve a false.

Captura celular y tablet, detalle y Logcat; publica tres commits descriptivos en GitHub. No subir build ni .gradle. Los vectores y portadas son ilustraciones originales creadas con apoyo de IA; declara su procedencia. Si se exige exportar desde Vector Asset, sustituye los ocho vectores con los nombres del Anexo A.

## Abrir correctamente en Android Studio

1. Extraer el ZIP completo. No abrirlo desde el explorador de archivos comprimidos.
2. En Android Studio, cerrar el proyecto anterior (File > Close Project).
3. Seleccionar Open y elegir la carpeta `Dispositivos_T11_Revisado` que contiene `settings.gradle.kts`, `gradlew.bat` y `app/`. No abrir solamente `app/` ni copiar sobre una plantilla Basic Views Activity.
4. Usar Gradle JDK 17 (Settings > Build, Execution, Deployment > Build Tools > Gradle). Instalar Android SDK Platform 35 desde SDK Manager si falta.
5. Sincronizar Gradle con conexión a Internet y ejecutar la configuración app. La primera pantalla debe decir Catálogo de Dispositivos, no First Fragment.
6. Verificar que aparecen ocho dispositivos, abrir un detalle, regresar y pulsar Ver libros para mostrar seis libros.
7. Para publicar: crear un repositorio público desde la cuenta autorizada, excluir archivos locales y hacer commits reales. Revisar las reglas del docente sobre autoría y uso de código compartido.

Configuración conservada: AGP 8.7.3, Kotlin 2.0.21, Gradle 8.9, compileSdk 35, targetSdk 34, minSdk 23. Se realizó revisión estática, no compilación en emulador.
