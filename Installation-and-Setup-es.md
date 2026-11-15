[English](Installation-and-Setup) · **Español**

# Instalación y configuración

Esta guía explica cómo instalar CyberLauncher, compilarlo desde el código fuente y mantenerlo actualizado (versión actual `v1.12.0`).

---

## Requisitos del sistema

| Requisito | Detalle |
|---|---|
| **Sistema operativo** | Windows 10/11 de 64 bits (`x64`) |
| **Runtime** | Ninguno (Electron incluye todas las dependencias) |
| **Instalador** | `CyberLauncher-Setup-{version}.exe` (NSIS, del orden de decenas de MB) |
| **Datos** | `%APPDATA%/CyberLauncher/` para configuración + caché de iconos |

---

## Métodos de instalación

### Instalador (recomendado)
1. Descarga `CyberLauncher-Setup-1.15.0.exe` desde [Versiones](https://github.com/CyberGems/CyberLauncher/releases/latest) (Windows 64 bits)
2. Ejecuta el `.exe` (asistente NSIS temático con marca personalizada y página de bienvenida)
3. Elige el directorio de instalación cuando se te pida (`allowToChangeInstallationDirectory`, elevación permitida)
4. Termina; la app se abre automáticamente (`runAfterFinish`)

### Qué hace el instalador
- Instala la aplicación y los accesos directos del menú Inicio (estándar de NSIS)
- Crea siempre un acceso directo en el escritorio (`createDesktopShortcut: always`)
- Abre la app al terminar; **no** ofrece iniciar con Windows durante la instalación (actívalo después desde la app)

### Primer inicio
1. Pulsa `Alt+Shift+L` para invocar el lanzador
2. Opcional: `Configuración → SISTEMA → ABRIR AUTOMÁTICAMENTE CON WINDOWS` (+ `INICIAR MINIMIZADO` para arrancar solo en la bandeja)
3. Opcional: `Configuración → COPIAS Y DATOS → Restaurar accesos` para incorporar las utilidades de Windows

### Windows SmartScreen

Windows puede mostrar un aviso de SmartScreen la primera vez que ejecutes el instalador de CyberLauncher; es normal hasta que Windows le dé reputación suficiente al archivo.

Para continuar:

1. Haz clic en **Más información**.
2. Haz clic en **Ejecutar de todos modos**.

---

## Compilar desde el código fuente

### Requisitos previos
| Herramienta | Versión |
|---|---|
| **Node.js** | v18+ (CI compila con Node 22) |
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

Las actualizaciones avisan; nunca se instalan a la fuerza:

1. Comprobación automática en segundo plano (también desde la bandeja o el modal Acerca de) → `Hay una actualización disponible ({versión})`
2. Vista previa de los cambios con el resumen bilingüe de notas de versión (en inglés o español según el idioma de la app).
3. Elige tu acción:
   - **Descargar actualización / Instalar al reiniciar:** la actualización se descarga en segundo plano y se instala silenciosamente al reiniciar.
   - **Omitir esta versión:** suprime todos los avisos de la versión actual hasta que llegue una más nueva.
4. El aviso de actualización muestra un resumen `Novedades` con enlace directo a la página de la versión en GitHub.

### Actualización manual
- `Acerca de → Buscar actualizaciones`, o descarga `CyberLauncher-Setup-{version}.exe` desde [Versiones](https://github.com/CyberGems/CyberLauncher/releases) e instálalo sobre la copia existente (se conserva la configuración)

---

## Ubicación de los datos (Electron `userData`)

| Dato | Ubicación |
|---|---|
| **Configuración** | `%APPDATA%/CyberLauncher/cyber-launcher-config.json` |
| **Ajustes del indexador** | `%APPDATA%/CyberLauncher/indexer_settings.json` |
| **Estado de la ventana** | `%APPDATA%/CyberLauncher/window-state.json` |
| **Caché de iconos** | `%APPDATA%/CyberLauncher/icon-cache/` |

`Acerca de → Abrir carpeta` la muestra en el Explorador; `Acerca de → Copiar diagnóstico` copia información del entorno para los informes de errores. Cierra la app antes de editar el JSON a mano.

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
