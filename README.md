# Amable Sleep · app Android

App Android de **Amable Sleep** (by Práctica Integral). Muestra la web https://gcalabro12.github.io/Amable-Sleep/ en un WebView y añade las funciones nativas: alarmas, «No molestar», modo avión, micrófono, ubicación, dictado y voz.

- Descarga: https://github.com/GCalabro12/Amable-Sleep-Android/releases/latest/download/SleepAmable.apk
- Web publicada: https://gcalabro12.github.io/Amable-Sleep/ (el código fuente de la web está en un repositorio privado aparte).
- Proyecto: `Android/` (Java + Gradle). El flujo `.github/workflows/compilar-android.yml` se lanza al cambiar `Android/` y publica `SleepAmable.apk` y `SleepAmable.aab` en una release.
- `Android/VERSION` es la versión de la app. El versionCode y la etiqueta de la release salen de `64 + número de ejecución` del workflow.
