# PreTriage Frontend Mobile

Aplicación mobile para pacientes del sistema de preclasificación de síntomas y admisión para guardias hospitalarias, pensada para reducir esperas y ordenar la cola antes de llegar al mostrador. Permite consultar hospitales, tiempos estimados en vivo, gestionar la inscripción remota y realizar entrevistas de preclasificación por chat o voz.

**Flujo del paciente**: selección de especialidad y centro de salud, entrevista guiada de síntomas, seguimiento del estado de la consulta y avisos de sanciones o ingreso por recepción.

**Integración operativa**: se conecta con el backend del sistema para que médicos y recepcionistas trabajen con la información previa y la cola actualizada.

**Participación en el proyecto**: colaboración en tareas de desarrollo dentro del equipo de Pretriage-Frontend-Mobile (junto a Matías Vidaurre como  principal responsable del frontend mobile).

---

## 🎯 Sobre el proyecto

**Objetivo del proyecto:**  
Desarrollar un sistema de preclasificación de síntomas de pacientes en hospitales (PreTriage).

**Objetivo del producto:**  
Facilitar el proceso de admisión y triage en guardias hospitalarias.

**Subobjetivos clave:**
* Permitir la carga anticipada de síntomas, antecedentes y documentación del paciente previo a la atención presencial.
* Orientar al paciente hacia el centro de salud más conveniente según su nivel de urgencia, ubicación y tiempo estimado de atención.
* Brindar al personal médico acceso anticipado a la información clínica inicial del paciente para agilizar la evaluación presencial.
* Permitir al personal administrativo gestionar pacientes incorporados fuera de la aplicación para mantener actualizada la cola dinámica de atención.


## 🛠️ Tecnologías utilizadas

* **Lenguaje multiplataforma**: Kotlin Multiplatform `2.3.21` (incluye Kotlin, Compose Compiler y plugins KMP).
* **Framework de UI**: Compose Multiplatform `1.10.3` (interfaz compartida, recursos y tooling).
* **Compilación Android**: Android Gradle Plugin (AGP) `8.11.2` (`compileSdk` `36`, `targetSdk` `36`, `minSdk` `24`).
* **Cliente HTTP**: Ktor Client `3.5.0` (`core`, `okhttp`, `darwin`, `content-negotiation`, `serialization-kotlinx-json`) y Ktor Client Auth `3.5.2`.
* **Serialización y fechas**: Kotlinx `kotlinx-serialization-json` `1.11.0` y `kotlinx-datetime` `0.8.0`.
* **Sistema de diseño**: Material 3 `1.10.0-alpha05` y Material Icons Extended `1.7.3`.
* **Navegación**: Voyager `2.2.21-1.10.3` (`navigator`, `screenmodel`, `lifecycle-kmp`).
* **Componentes base Android**: AndroidX `lifecycle` `2.10.0`, `activity-compose` `1.13.0`, `appcompat` `1.7.1`, `core-ktx` `1.18.0` y `core-splashscreen` `1.2.0`.
* **Mapas y geolocalización**: MapLibre Android SDK `13.3.1`, Google Maps Compose `8.3.0`, Play Services Maps `20.0.0` y Play Services Location `21.4.0`.
* **Selector de archivos**: CMP File Picker `1.0.7` / `1.1.7`.
* **Pruebas**: Kotlin Test `2.3.21`, JUnit `4.13.2`, AndroidX Test Ext JUnit `1.3.0` y Espresso `3.7.0`.

---

## 💻 Requisitos para desarrollo local

1. Crea `local.properties` a partir de [`local.properties.example`](https://github.com/FrancoCallero/Pretriage-Frontend-Mobile/blob/main/local.properties.example) (sin subirlo a Git) y define `sdk.dir`, `MAPS_API_KEY`, `AUTH0_CLIENT_ID` y, si aplica, `DEV_TOKEN`.
2. Configura `BACKEND_BASE_URL` en `local.properties` (o como propiedad de Gradle `-PBACKEND_BASE_URL=...`) con una URL `http://` o `https://` sin parámetros ni fragmentos (por defecto `http://10.0.2.2:8080`). Si cambias la URL, recompila y reinstala.
3. Levanta el backend antes de abrir la app (en LAN o dispositivo físico, habilita el puerto en el firewall).
4. **Compilar y ejecutar:**
   - **Android:** `./gradlew :composeApp:assembleDebug` (Windows: `.\gradlew.bat :composeApp:assembleDebug`).
   - **iOS:** abre [`/iosApp`](https://github.com/FrancoCallero/Pretriage-Frontend-Mobile/blob/main/iosApp) en Xcode o ejecuta desde el IDE.

## 🔐 Variables de entorno

Configura estas claves en `local.properties` (basado en [`local.properties.example`](https://github.com/FrancoCallero/Pretriage-Frontend-Mobile/raw/refs/heads/main/local.properties.example); no lo subas a Git):

- `sdk.dir`: ruta del SDK de Android (usa `/` en Windows).
- `BACKEND_BASE_URL`: URL base del backend (por defecto `http://10.0.2.2:8080`).
- `DEV_TOKEN`: token opcional para desarrollo; déjalo vacío para login normal.
- `MAPS_API_KEY`: clave de la API de mapas.
- `AUTH0_CLIENT_ID`: identificador de cliente de Auth0.

## 👥 Equipo
Este proyecto fue desarrollado en equipo:

- **Franco Callero**: Desarrollador Backend Sr. y Product Owner Sr.
- **Matías Nicolás Canevaro**: Analista de QA Sr., Scrum Master Sr y Líder del proyecto.
- **Valentín Nehuen Manfredi**: Desarrollador Mobile Frontend Sr. y Arquitecto Sr.
- **Matías Javier Vidaurre**: Analista Funcional Sr., Desarrollador Web Frontend Sr. y Product Manager Sr.
