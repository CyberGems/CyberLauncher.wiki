[English](Installation-and-Setup) · **Español**

# Instalación y configuración

Esta guía explica cómo instalar CyberLauncher, compilarlo desde el código fuente y mantenerlo actualizado.

---

## Requisitos del sistema

| Requisito | Mínimo |
|---|---|
| **Sistema operativo** | Windows 10 u 11 de 64 bits |
| **Arquitectura** | x64 |
| **Procesador** | Doble núcleo a 1 GHz o equivalente |
| **Memoria** | 2 GB |
| **Espacio en disco** | ~150 MB |
| **Entorno de ejecución** | Ninguno (Electron incluye todas las dependencias) |
| **Privilegios** | Usuario estándar |
---

## Métodos de instalación

### Instalador (recomendado)
1. Descarga el instalador (`CyberLauncher-Setup-{version}.exe`) desde [Versiones](https://github.com/CyberGems/CyberLauncher/releases/latest) (Windows 64 bits)
2. Ejecuta el `.exe` y elige inglés, español, alemán, francés, italiano o portugués (Brasil). El selector también aparece al reinstalar.
3. Elige el directorio de instalación cuando se te pida (`allowToChangeInstallationDirectory`, elevación permitida)
4. Termina; la app se abre automáticamente (`runAfterFinish`)

### Qué hace el instalador
- Instala la aplicación y los accesos directos del menú Inicio (estándar de NSIS)
- Crea siempre un acceso directo en el escritorio (`createDesktopShortcut: always`)
- Abre la app al terminar; **no** ofrece iniciar con Windows durante la instalación (actívalo después desde la app)

### Windows SmartScreen

Windows puede mostrar un aviso de SmartScreen la primera vez que ejecutes el instalador de CyberLauncher; es normal hasta que Windows le dé reputación suficiente al archivo.

Para continuar:

1. Haz clic en **Más información**.
2. Haz clic en **Ejecutar de todos modos**.

---

## Primer arranque

En el primer inicio, CyberLauncher abre su diálogo de configuración rápida. Elige el idioma de la interfaz, revisa las cinco categorías iniciales con sus cinco favoritos y cinco accesos, y activa opcionalmente el Asistente CyberBot con el nombre con el que debe llamarte. **Omitir** o `Esc` cierran el diálogo antes de tiempo.

El lanzador no tiene un botón propio para reabrir la configuración rápida. Vuelve a abrir el mismo diálogo desde la paleta de comandos con **Configuración rápida**; también se abre tras un restablecimiento de fábrica completo que incluye apps y datos.

Después de la configuración, pulsa `Alt+Shift+L` para invocar el lanzador. En Configuración puedes activar **ABRIR AUTOMÁTICAMENTE CON WINDOWS** (con **INICIAR MINIMIZADO** para arrancar solo en la bandeja) y usar **Restaurar accesos** en **RESPALDO Y DATOS** para incorporar las utilidades de Windows.

---

## Compilar desde el código fuente

### Requisitos previos
| Herramienta | Versión |
|---|---|
| **Node.js** | 22.12 o posterior (CI compila con Node 22) |
| **Git** | Cualquier versión reciente |
| **Windows** | Necesario para empaquetar (NSIS + `open-taskbar-settings.exe`) |

### Preparación

```powershell
# Clonar el repositorio
git clone https://github.com/CyberGems/CyberLauncher.git
cd CyberLauncher

# Instalar dependencias
npm install

# Ejecutar en modo desarrollo
npm run dev
```

### Compilar para producción

```powershell
# Compilar la web y empaquetar el instalador Electron (salida: release/)
npm run build:electron
```

Las versiones se publican al subir una etiqueta `v*`: CI (`Release Installer`) compila en `windows-latest`, sube `release/*.exe` + `latest.yml` y publica las versiones de GitHub **primero como borradores**, para poder revisar las notas (plantilla + checksum SHA256) antes de hacerlas públicas.

### Comprobaciones e iconos

```powershell
npm run lint      # tsc --noEmit, debe pasar antes de las PR
npm run icons     # regenera los iconos de public/ (necesita los másteres de artifacts/, excluidos de git: PNG 1024px + ICO multiresolución)
```

---

## Inicio automático

- `Configuración → SISTEMA → ABRIR AUTOMÁTICAMENTE CON WINDOWS` (+ `INICIAR MINIMIZADO` = abrir en la bandeja sin mostrar la ventana)
- Alternativa: Configuración de Windows → Aplicaciones → Inicio → activa CyberLauncher

---

## Flujo de actualización automática

El lanzador busca actualizaciones en segundo plano y reúne en un solo panel las novedades, el progreso de descarga y los controles de instalación. Abre una actualización pendiente desde la barra superior o con **Ctrl+U**. Gestiona los avisos automáticos en **Configuración → Sistema → Avisos de actualización**.

1. Revisa las novedades en el idioma de la app cuando exista una sección traducida; si no, se muestra la fuente en inglés. Las versiones históricas conservan sus secciones en inglés y español. También puedes abrir las notas completas en GitHub.
2. Elige **Actualizar ahora** para descargar el instalador. Puedes cancelar la descarga o dejar que termine en segundo plano. En modo portátil, **Descargar versión portable** abre la descarga.
3. Elige **Reiniciar para actualizar** cuando quieras instalar. **Más tarde** oculta el panel y **Omitir versión** ignora esa versión hasta que haya otra más reciente.

### Actualización manual

- Elige **Buscar actualizaciones** en Acerca de o en la bandeja. También puedes descargar `CyberLauncher-Setup-{version}.exe` desde [Versiones](https://github.com/CyberGems/CyberLauncher/releases/latest) e instalarlo sobre la copia existente para conservar tu configuración.

---

## Ubicación de los datos (Electron `userData`)

| Dato | Ubicación |
|---|---|
| **Configuración** | `%APPDATA%/CyberLauncher/cyber-launcher-config.json` |
| **Ajustes del indexador** | `%APPDATA%/CyberLauncher/indexer_settings.json` |
| **Estado de la ventana** | `%APPDATA%/CyberLauncher/window-state.json` |
| **Caché de iconos** | `%APPDATA%/CyberLauncher/icon-cache/` |

`Configuración → RESPALDO Y DATOS → ALMACENAMIENTO Y DIAGNÓSTICO → Abrir Carpeta de Datos` la muestra en el Explorador; `Acerca de → Copiar diagnóstico` copia información del entorno para los informes de errores. Cierra la app antes de editar el JSON a mano.

---

## Desinstalación

### Desinstalación estándar
1. Configuración de Windows → Aplicaciones → Aplicaciones instaladas
2. Busca CyberLauncher → **Desinstalar** (el desinstalador NSIS usa el ICO de la app)

### Qué se elimina
- Archivos del programa
- Accesos directos del menú Inicio y del escritorio
- Entrada de inicio automático

### Qué se conserva
- `%APPDATA%/CyberLauncher` (configuración, ajustes del indexador y caché de iconos)

> Para eliminar todos los datos, borra manualmente `%APPDATA%/CyberLauncher` después de desinstalar.
