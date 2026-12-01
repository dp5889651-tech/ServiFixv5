# ServiFix Android

App Android nativa (Kotlin + Jetpack Compose + Retrofit) que consume la API REST de ServiFix Manager.

## Pasos
1. Arranca MySQL y Flask (`python run.py`, ver `API_ANDROID.md` del proyecto Flask).
2. Abre esta carpeta en Android Studio (File > Open) y espera el *Gradle Sync*.
3. **Emulador**: no cambies nada (`10.0.2.2` = tu PC).
   **Servidor en la nube**: compila con `-PapiUrl=https://TU-SERVIDOR/` o define la variable `API_URL` (ver `GITHUB_APK.md`).
   La app solo permite HTTP hacia el emulador; para el resto exige HTTPS.
4. Ejecuta (▶). Ingresa con el correo del empleado o el usuario (ej. `admin`) y la contraseña.

## Estructura
- `data/` Modelos, `ApiService` (Retrofit), `ApiClient` (OkHttp + token), `SessionStore` (sesión guardada)
- `ui/AppViewModel.kt` estado y llamadas a la API
- `ui/Screens.kt` Login, Inicio (dashboard + menú por rol), Tickets, Nuevo ticket, Listados

## Módulos (solo Administrador)
Clientes (con sedes), usuarios del sistema, empleados, usuarios cliente, técnicos, equipos, switches,
servidores, VLANs, escaneos y mantenimientos: crear, editar, activar/desactivar y eliminar donde la web lo permite.
Además: Tickets (todos los roles 1 y 3), Solicitudes y Registro de accesos (solo lectura).
Los formularios los describe la API, así que un campo nuevo en el servidor aparece sin tocar la app.
