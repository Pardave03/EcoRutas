# EcoRutas

Aplicación Android para el registro de rutas y pesajes de **EcoRecicla**. Funciona sin conexión: los pesajes se guardan localmente y se sincronizan con el backend **EcoAPI** cuando hay red.

Está escrita con Kotlin Multiplatform (módulo `shared`) y Compose Multiplatform (interfaz). El destino actual es Android.

## Tecnologías

- Kotlin 2.4.10, Kotlin Multiplatform y Compose Multiplatform 1.11.1 (Material 3)
- Ktor 3.3.1 (cliente HTTP con OkHttp en Android) y kotlinx.serialization 1.9.0
- SQLDelight 2.1.0 (base SQLite local, consultas observadas con `Flow`)
- Koin 4.2.0 (inyección de dependencias)
- Android Gradle Plugin 9.3.1, `compileSdk` 36, `minSdk` 24, `targetSdk` 36
- Android Keystore (AES-GCM) para cifrar el token

## Arquitectura

- `androidApp/`: actividad principal e interfaz Compose.
- `shared/`: DTO, cliente Ktor, sincronización y SQLDelight (código común y `androidMain` para el almacenamiento seguro en Android).
- Koin crea un único `HttpClient`.
- La pantalla de ruta y pesajes observa exclusivamente consultas SQLDelight mediante `Flow`.
- El JWT se cifra con una clave AES-GCM de Android Keystore y se guarda cifrado en preferencias.
- La base SQLite guarda ruta, puntos y pesajes (tablas `punto_local`, `ruta_local` y `pesaje_local`).
- **Sincronización:** un pesaje nuevo recibe un ID negativo y estado `PENDIENTE`. Al sincronizar, primero se suben todos los pendientes en orden de creación y después se descargan puntos, ruta y perfil. Ante un error HTTP, el pendiente permanece local y se muestra el error.

## Estructura de carpetas

```text
EcoRutas/
├── androidApp/
│   └── src/main/             # AndroidManifest.xml, MainActivity.kt (Compose)
│   └── src/debug/res/xml/    # network_security_config.xml (HTTP permitido solo en debug)
├── shared/
│   ├── src/commonMain/kotlin/pe/upeu/ecorutas/   # EcoModels.kt, EcoServices.kt
│   ├── src/androidMain/kotlin/pe/upeu/ecorutas/  # AndroidServices.kt (almacenamiento del token)
│   └── src/commonMain/sqldelight/                # Eco.sq (esquema y consultas)
├── gradle/                   # Catálogo de versiones (libs.versions.toml) y Gradle Wrapper
├── build.gradle.kts
├── settings.gradle.kts
└── gradlew
```

## Requisitos

- Java 17
- Android SDK con la plataforma 36
- Gradle Wrapper incluido en el repositorio (no requiere instalar Gradle)
- Backend [EcoAPI](https://github.com/Pardave03/EcoAPI) en ejecución, con PostgreSQL

## Configuración

Crea `local.properties` con la ruta de tu SDK de Android (este archivo no se sube al repositorio):

```bash
printf 'sdk.dir=%s/Android/Sdk\n' "$HOME" > local.properties
```

La dirección del backend no se configura en el código: se escribe en la pantalla de inicio de sesión.

- **Emulador:** la URL inicial es `http://10.0.2.2:8080`.
- **Teléfono físico:** escribe `http://IP_LOCAL_DEL_EQUIPO:8080` (misma red Wi-Fi; el backend debe escuchar en la interfaz local).

HTTP local se permite solo en la APK de depuración.

## Variables de entorno

No requiere variables de entorno ni secretos en el código. Las credenciales se introducen en la aplicación al iniciar sesión.

## Compilación y ejecución

```bash
./gradlew :androidApp:assembleDebug
adb install -r androidApp/build/outputs/apk/debug/androidApp-debug.apk
```

APK generado: `androidApp/build/outputs/apk/debug/androidApp-debug.apk`.

Pruebas de la lógica compartida:

```bash
./gradlew :shared:testAndroidHostTest
```

## Uso

1. Inicia EcoAPI.
2. Entra en la app con un usuario de prueba del backend (por ejemplo, `operario1`; su contraseña de demostración no se incluye en este README).
3. La app sincroniza la ruta y los puntos.
4. Desconecta internet, registra un pesaje en un punto y comprueba que tiene un ID negativo en **Sync**.
5. Restaura la conexión y pulsa **Sincronizar ahora**. El ID se reemplaza por el del servidor y aparece el peso neto calculado por EcoAPI.
6. **Perfil** muestra el usuario y los privilegios descargados. **Cerrar sesión** elimina el token cifrado.

## API consumida (EcoAPI)

| Método | Ruta | Uso |
| --- | --- | --- |
| POST | `/api/v1/auth/login` | Inicio de sesión (devuelve el token) |
| GET | `/api/v1/usuarios/me` | Perfil y privilegios |
| GET | `/api/v1/puntos?pagina=0&tamano=100` | Puntos de recolección |
| GET | `/api/v1/rutas/hoy` | Ruta del día |
| POST | `/api/v1/pesajes` | Envío de pesajes pendientes |

Las correcciones, anulaciones, omisiones y cierre de ruta permanecen en el backend para su siguiente integración en la interfaz móvil.

## Autor

**Pardave03**
