<p align="center">
  <img src="docs/assets/aura-banner.png" alt="Aura TV — Mobile & Android TV" width="620">
</p>

<h1 align="center">Aura TV</h1>

<p align="center">
  <b>Cine, series y TV en Android y Android TV, con una experiencia visual premium.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/github/v/release/git14917-ctrl/Aura-TV?style=for-the-badge&label=Versi%C3%B3n&color=7c3aed" alt="Última versión">
  <img src="https://img.shields.io/badge/Android-7.0%2B-22c55e?style=for-the-badge&logo=android&logoColor=white" alt="Android 7.0+">
  <img src="https://img.shields.io/badge/APK-126.2%20MB-0ea5e9?style=for-the-badge" alt="Tamaño del APK">
  <img src="https://img.shields.io/badge/Firma-verificada-010f03fa?style=for-the-badge" alt="Firma verificada">
</p>

<p align="center">
  <a href="https://github.com/git14917-ctrl/Aura-TV/releases/latest/download/AuraTV.apk">
    <img src="https://img.shields.io/badge/Descargar%20APK-7c3aed?style=for-the-badge&logo=android&logoColor=white" alt="Descargar APK">
  </a>
  <a href="https://github.com/git14917-ctrl/Aura-TV/releases/latest">
    <img src="https://img.shields.io/badge/Ver%20release-22c55e?style=for-the-badge&logo=github&logoColor=white" alt="Ver último release">
  </a>
  <a href="https://github.com/git14917-ctrl/Aura-TV/releases/latest/download/update.json">
    <img src="https://img.shields.io/badge/Canal%20de%20actualizaciones-0ea5e9?style=for-the-badge&logo=json&logoColor=white" alt="Canal de actualizaciones">
  </a>
</p>

---

## ✨ ¿Qué es Aura TV?

Aura TV es una app de entretenimiento para **teléfono, tablet y Android TV** que reúne un catálogo visual de películas y series, filtros inteligentes, recomendaciones personalizadas y un reproductor propio. Todo con una interfaz HDR inspirada en el logo: cian, azul, violeta y magenta sobre azul noche.

> 📦 Este repositorio es el **canal oficial de descargas y actualizaciones** de Aura TV.

---

## 🌟 Lo que hace especial a Aura TV

| | |
| :--- | :--- |
| 🎬 **Inicio cinematográfico** | Héroes animados diarios de Películas y Series, zoom Ken Burns, fundido cruzado y fondo continuo del héroe. |
| 🎛️ **Filtros TMDB en español** | Categorías, año/década, calificación, clasificación de edad, duración, estado de series, plataformas, estudio y país. |
| 🧠 **Recomendador Aura** | Un asistente de 5 pasos con **6,912 combinaciones** que calcula afinidad con nota, votos, género, ambiente, época y compañía. |
| 📺 **Reproductor Media3** | Controles propios, pantalla completa, selector de pistas, subtítulos SRT/VTT y ajuste de sincronización manual o asistido por frase. |
| 🧩 **Catálogos y extensiones** | Catálogos de cine y series con filtros TMDB y la posibilidad de añadir addons, plugins o complementos similares. Esos complementos **no son distribuidos por Aura TV**: los aporta y configura cada usuario bajo su propia responsabilidad. |
| 📱 **Móvil y Android TV** | Barra flotante transparente, navegación cuidada con control remoto, foco TV a color, barra superior que se oculta al bajar. |
| 🔄 **Actualizaciones integradas** | La app consulta `update.json`, descarga el APK, verifica el SHA-256 y comprueba la firma antes de instalar. |

---

## 🚀 Instalación en 3 pasos

1. **Descarga el APK** desde [la última versión](https://github.com/git14917-ctrl/Aura-TV/releases/latest/download/AuraTV.apk).
2. Si Android lo pide, activa **Instalar apps desconocidas** para tu navegador o explorador de archivos.
3. Abre `AuraTV.apk` y pulsa **Instalar**.

> 💡 La descarga pesa ~126 MB: se recomienda Wi-Fi y mantener la pantalla activa hasta terminar.

### 🖥️ Instalación por ADB (opcional)

```powershell
adb install -r AuraTV.apk
```

Si actualizas desde Aura TV 0.1.67 o superior, se conservan tus datos porque todos los releases usan la misma firma.

---

## 📲 Actualizaciones automáticas

Aura TV revisa este manifiesto en **Ajustes → Actualizaciones**:

```text
https://github.com/git14917-ctrl/Aura-TV/releases/latest/download/update.json
```

- Busca actualizaciones como máximo cada 6 horas y permite comprobar manualmente en cualquier momento.
- Verifica el **SHA-256** del APK y que esté firmado con la misma llave antes de abrir el instalador.
- Si una actualización es obligatoria, se muestra como aviso no posponible.
- Sin conexión, la app sigue funcionando; nunca se queda bloqueada por un fallo de GitHub.

---

## 🔐 Verificación de la última entrega (`0.1.93`)

| Dato | Valor |
| --- | --- |
| Versión / `versionCode` | `0.1.93` / `94` |
| Paquete | `com.auratv.app` |
| Tamaño del APK | `132,293,668` bytes (126.2 MB) |
| SHA-256 del APK | `7aecf01df5fd9a102cec24124dfd34cdaf181cf7d46aa83d1b6fb561e55407b7` |
| Huella de firma | `010f03fa3346bacfbe89b429003d96cc1413cba0c70333e71423afa369200077` |

Comprueba el archivo descargado:

```powershell
Get-FileHash .\AuraTV.apk -Algorithm SHA256
```

Los hashes y el tamaño siempre vigentes están en [`update.json`](https://github.com/git14917-ctrl/Aura-TV/releases/latest/download/update.json). Cada release incluye también `AuraTV.apk.sha256`, `update.json` y notas en `LEEME.md`.

### ⚠️ ¿Error de firma al actualizar?

El mensaje **«el APK no está firmado con la misma llave»** no significa que el APK nuevo esté mal: significa que la app instalada en ese dispositivo se firmó con otra llave (por ejemplo, un APK de depuración o de otra tienda). Para solucionarlo, desinstala Aura TV en ese dispositivo e instala el `AuraTV.apk` de este repositorio; las siguientes actualizaciones ya funcionarán.

---

## 🧩 Stack y compatibilidad

- **Android:** 7.0 o superior (API 24) · `targetSdk 36`
- **Tecnología:** Kotlin · Jetpack Compose · Material 3 · Navigation Compose · Media3/ExoPlayer · OkHttp · Coil · TMDB
- **Motor nativo:** Rust para el análisis HLS
- **Extensibilidad:** el usuario puede añadir sus propios addons o plugins compatibles; estos complementos no forman parte de la app ni son distribuidos por este proyecto.

---

## ⚖️ Aviso legal y responsabilidad

- **Aura TV no distribuye contenido audiovisual:** no aloja, enlaza ni suministra películas, series, canales ni material protegido por derechos de autor.
- La app ofrece catálogos, filtros y una interfaz de reproducción; **los addons, plugins o complementos similares que el usuario añada no son distribuidos, mantenidos ni respaldados por Aura TV** y son responsabilidad exclusiva de quien los instala y utiliza.
- El uso de la aplicación y de cualquier complemento es **responsabilidad exclusiva del usuario**. Aura TV no se hace responsable del uso que terceros den a la app ni de las consecuencias derivadas de ese uso.
- Utiliza la app únicamente con contenido al que tengas derecho de acceso y respeta la legislación vigente de tu país.

---

## ❤️ Créditos

Hecho con cariño para disfrutar tu contenido sin fricción. Si este proyecto te resulta útil, ¡deja una ⭐ en el repositorio!

<p align="center">
  <a href="https://github.com/git14917-ctrl/Aura-TV/releases/latest">
    <img src="https://img.shields.io/badge/Descargar%20Aura%20TV-7c3aed?style=for-the-badge&logo=android&logoColor=white" alt="Descargar Aura TV">
  </a>
</p>
