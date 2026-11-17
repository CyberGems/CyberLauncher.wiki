[English](Settings) · **Español**

# Configuración

La configuración vive en el diálogo de Configuración (icono de engranaje), organizado en 7 pestañas: `GENERAL`, `APARIENCIA`, `SISTEMA`, `CYBERBOT`, `COPIAS Y DATOS`, `ESCÁNER WS`, `MOTOR DE BÚSQUEDA`. Todo se guarda en `%APPDATA%/CyberLauncher/cyber-launcher-config.json` y se incluye en la exportación de copias. Las opciones de CyberBot se documentan en [Compañero](Companion-es).

---

## GENERAL
| Opción | Descripción |
|---|---|
| **IDIOMA DE LA INTERFAZ** | English / Español, cambio instantáneo (`Selecciona el idioma de visualización de los menús y paneles de CyberLauncher`) |
| **ATAJO DE ACTIVACIÓN** | Haz clic en el campo y pulsa la combinación (`Pulsa la combinación de teclas...`); `Restablecer atajo por defecto (Alt+Shift+L)` |
| **ESCALA DE CUADRÍCULA DE TARJETAS** | `Ajusta la escala de la cuadrícula para ver más o menos apps sin desplazarte` (densidad de tarjetas, no zoom global) |
| **MONITOR DE PANTALLA** | Ancla un monitor o elige `Seguir cursor` (`...para abrir donde actives (atajo, esquina o bandeja)`) |
| **ESQUINAS ACTIVAS DE PANTALLA** | Selección múltiple de `Esquinas activas` + `Retardo de activación` (`Evita activaciones accidentales`) |
| **Mostrar icono en la bandeja del sistema** | `Muestra el icono de CyberLauncher en el panel de la barra de tareas de Windows` |

---

## APARIENCIA
| Opción | Descripción |
|---|---|
| **TIPO DE FONDO** | `Imagen` / `Degradado` / `Sólido` |
| **IMÁGENES DE FONDO PREDEFINIDAS** | `Elige una predefinida, súbela desde tu PC o pega la URL de una imagen` (un clic, vista previa en vivo) |
| **FONDO PERSONALIZADO (URL)** | Pega la URL + **Aplicar** o **Examina** un archivo local; la 4.ª casilla es persistente (`Quitar imagen personalizada` la borra) |
| **NIVEL DE DESENFOQUE DE FONDO** | `Ajusta la intensidad del desenfoque del fondo para mejorar la legibilidad` (el desenfoque se oculta y vuelve en vivo al ajustar) |
| **OPACIDAD DEL FONDO** | `Controla la transparencia del fondo de la ventana del lanzador` |
| **Intensidad de cristal** | Fuerza del efecto de vidrio esmerilado de los paneles |
| **ESCALA DE LA INTERFAZ** | `Ajusta la escala de representación global de la interfaz de CyberLauncher` (zoom global, distinto de la escala de tarjetas) |

Consulta [Personalización](Customization-es) para más detalles.

---

## SISTEMA
| Opción | Descripción |
|---|---|
| **ABRIR AUTOMÁTICAMENTE CON WINDOWS** | `Abre CyberLauncher automáticamente al iniciar sesión en Windows` |
| **INICIAR MINIMIZADO** | `Al abrir con Windows, va a la bandeja sin mostrar la ventana` |
| **Ocultar al hacer clic en el fondo** | `Al hacer clic en el fondo del lanzador se oculta automáticamente en la bandeja del sistema` |
| **Ocultar al perder el foco** | `Al hacer clic fuera de la ventana del lanzador se minimiza automáticamente` (desactivado por defecto en instalaciones nuevas; el lanzador se oculta al abrir un acceso salvo que esté anclado) |
| **Anclar icono en la bandeja del sistema de Windows** | Tarjeta que abre la configuración de iconos de la barra de tareas mediante el auxiliar nativo (`Abrir Configuración`) |
| **Reiniciar estado de la vista al abrir** | `Al abrir el lanzador, borra búsqueda/filtro/desplazamiento y pone la categoría en 'Todo' (una vez por apertura)` |
| **Mostrar reloj digital en la barra superior** | `Muestra la hora digital en la cabecera junto a los monitores de CPU y RAM` |
| **Mostrar tiempo de actividad en el pie** | Segmento de tiempo de actividad del pie |
| **Mostrar contador de aperturas en el pie** | Segmento de aperturas de las últimas 24 h |
| **Mostrar fecha y hora en el pie** | Segmento de reloj del pie (un clic abre el Programador) |

> ⚠️ Dos cosas que antes figuraban aquí **no existen** en v1.9.1: no hay interruptor de `Animaciones` (`sys_animations` es una cadena huérfana en `locales.ts`, nunca se muestra) ni ajuste de animación de fundido `Blur hide` (`sys_blur_hide` tampoco se muestra; el ocultado real son los dos interruptores anteriores).

---

## COPIAS Y DATOS (`Gestiona copias de configuración, almacenamiento de datos y optimización de caché`)
| Sección | Contenido |
|---|---|
| **COPIAS AUTOMÁTICAS** | Interruptor `Activar copias automáticas`, intervalo en horas, copias conservadas (`1, 3, 5 o 7 copias`, por defecto: 3) y selector de carpeta de destino con reinicio rápido |
| **COPIAS DE SEGURIDAD** | `Exportar configuración` (`Guarda tus apps y ajustes en un archivo JSON`) / `Importar configuración` (`Restaura una copia de ajustes anterior (.json)`): cubre apps (con iconos personalizados incrustados), categorías, favoritos, barra, tema (incluidos fondos personalizados), atajos, ajustes del lanzador, configuración del indexador y tareas programadas. Nota: la configuración del indexador y las tareas programadas se incluyen en la exportación a partir de la próxima versión; la exportación de v1.15.0 aún no las incluye |
| **MANTENIMIENTO DE CACHÉ → MANTENIMIENTO DE ICONOS** | `Actualizar todos los iconos` (`Vuelve a extraer iconos de aplicaciones modificadas o actualizadas y elimina archivos huérfanos de la caché en disco`, `¡Iconos actualizados! ({count} renovados, {cleaned} huérfanos eliminados)`) + `COMPROBAR ICONOS AL INICIAR AUTOMÁTICAMENTE` (renovación silenciosa en segundo plano) + `VERIFICAR ACCESOS ROTOS AL INICIAR` (comprueba en segundo plano si los destinos detrás de tus accesos, incluidos los paquetes de la Microsoft Store, siguen disponibles y avisa con sus nombres) |
| **ALMACENAMIENTO Y DIAGNÓSTICO** | Información de la carpeta de datos y diagnóstico (se complementa con `Acerca de → Copiar diagnóstico`) |
| **Accesos directos de Windows por defecto** | `Añade accesos a utilidades esenciales de Windows (Calculadora, Paint, Configuración, Explorador de archivos, PowerShell Admin, etc.) a la barra y a favoritos` — botón `Restaurar accesos` |

---

## ESCÁNER WS (`APLICACIONES UWP Y MSIX — Gestión nativa de aplicaciones de la Windows Store (AUMID)`)
| Elemento | Descripción |
|---|---|
| **ESCANEAR WINDOWS STORE** | `Descubre y cataloga automáticamente las aplicaciones UWP instaladas en tu sistema` |
| **Cuadro de búsqueda** | `Buscar en la Windows Store...` |
| **IMPORTAR** | Abre la confirmación destacando icono y nombre de la app; recuerda la categoría elegida durante la sesión |
| **Registro** | `Iniciando escaneo de aplicaciones de la Windows Store...` → `Escaneo completado correctamente` |

Estado vacío: `Aún no hay aplicaciones UWP catalogadas. Pulsa 'Escanear Windows Store' arriba para empezar.` Consulta [Lanzamiento y búsqueda](Launch-and-Search-es).

---

## MOTOR DE BÚSQUEDA (`Motor híbrido de indexación de sistema de archivos y accesos directos`)
| Opción | Descripción |
|---|---|
| **SERVICIO DE BÚSQUEDA INDEXADA** | `Activa la indexación global de archivos en segundo plano con velocidad tipo Everything` |
| **ESTADO DEL MOTOR** | `SYSTEM ONLINE` / `DISABLED` + contador de `ARCHIVOS INDEXADOS` |
| **NIVEL DE PROFUNDIDAD** | `Los niveles altos buscan en directorios más profundos pero consumen más espacio temporal en la ejecución inicial` |
| **UNIDADES DEL SISTEMA DETECTADAS** | Destinos de indexación de unidad completa (`No se han detectado unidades lógicas del sistema.` si no hay) |
| **DIRECTORIOS AUTORIZADOS PARA INDEXAR** | Carpetas personalizadas con `AÑADIR DIRECTORIO` |
| **INCLUIR CARPETAS OCULTAS (DOTFILES)** | `Muestra en los resultados las carpetas que empiezan por punto (p. ej. .codex, .git)` |
| **INDEXAR DENTRO DE CARPETAS OCULTAS** | `Analiza recursivamente todo el contenido de las carpetas ocultas. Aumenta el consumo de recursos` |

---

## Archivos de configuración (Electron `userData` = `%APPDATA%/CyberLauncher`)

| Archivo | Propósito |
|---|---|
| `cyber-launcher-config.json` | Todos los ajustes, apps, categorías, favoritos, anclajes de la barra, historial de aperturas y tareas programadas |
| `indexer_settings.json` | Ajustes del servicio indexador |
| `window-state.json` | Límites y estado de la ventana |
| `icon-cache/` | Iconos de apps extraídos (los huérfanos se limpian con Mantenimiento de iconos) |

### Edición manual
- Cierra CyberLauncher primero (reescribe la configuración en cada cambio; los edits en caliente se sobrescriben)
- Edita el JSON, guarda y reinicia

---

## Reinicios

> En v1.9.1 no hay un botón global de restablecimiento de fábrica; los reinicios son por área:

| Destino | Cómo |
|---|---|
| Atajo de activación | `Restablecer atajo por defecto (Alt+Shift+L)` |
| MÁS USADOS | Clic derecho en el panel → `Reiniciar más usados` (confirmación) |
| MÁS RECIENTES | Clic derecho en el panel → `Reiniciar más recientes`; por elemento `Quitar de recientes` |
| Historial de ejecuciones | HUD de historial → `BORRAR MEMORIA` |
| Ranura de fondo personalizado | `Quitar imagen personalizada` (X en la 4.ª miniatura) |
| Utilidades de Windows en barra y favoritos | `Restaurar accesos` (Copias y datos) |
| Borrado completo | Exporta primero si hace falta, cierra la app, borra `cyber-launcher-config.json` (+ `indexer_settings.json`, `icon-cache/`) y reinicia |
