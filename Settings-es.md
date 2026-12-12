[English](Settings) · **Español**

# Configuración

La configuración vive en el diálogo de Configuración (icono de engranaje), organizado en 6 pestañas: `GENERAL`, `APARIENCIA`, `SISTEMA`, `ASISTENTE CYBERBOT`, `RESPALDO Y DATOS`, `BUSCADOR`. Todo se guarda en `%APPDATA%/CyberLauncher/cyber-launcher-config.json` y se incluye en la exportación de copias. Las opciones de CyberBot se documentan en [Compañero](Companion-es).

![Panel de ajustes de CyberLauncher en español, con la pestaña General mostrando idioma, atajo, monitor y esquinas activas](images/settings-general-es.png)

*Panel de ajustes (pestaña General) con pestañas buscables de idioma, atajos, apariencia, sistema, Asistente CyberBot, respaldo y buscador.*

---

## GENERAL
| Opción | Descripción |
|---|---|
| **IDIOMA DE LA INTERFAZ** | Inglés, español, alemán, francés, italiano y portugués (Brasil), cambio instantáneo; guardado en ajustes y respaldos. Consulta [Idiomas y localización](Languages-and-Localization-es) para conocer el respaldo y los límites de revisión. |
| **ATAJO DE ACTIVACIÓN** | Haz clic en el campo y pulsa la combinación (`Pulsa la combinación de teclas...`); `Restablecer atajo por defecto (Alt+Shift+L)` |
| **MONITOR DE PANTALLA** | Ancla un monitor o elige `Seguir cursor` (`...para abrir donde actives (atajo, esquina o bandeja)`) |
| **ESQUINAS ACTIVAS DE PANTALLA** | Selección múltiple de `Esquinas activas` + `Retardo de activación` (`Evita activaciones accidentales`) |

---

## APARIENCIA
| Opción | Descripción |
|---|---|
| **Tamaño de las cards** | Ajusta el tamaño de la cuadrícula. |
| **Elementos visibles** | Controla el reloj superior, el tiempo de actividad, el contador de lanzamientos y la fecha y hora del pie. |
| **TIPO DE FONDO** | `Imagen` / `Degradado` / `Sólido` |
| **IMÁGENES DE FONDO PREDEFINIDAS** | `Elige una predefinida, súbela desde tu PC o pega la URL de una imagen` (un clic, vista previa en vivo) |
| **FONDO PERSONALIZADO (URL)** | Pega la URL + **Aplicar** o **Examina** un archivo local; la 4.ª casilla es persistente (`Quitar imagen personalizada` la borra) |
| **NIVEL DE DESENFOQUE DE FONDO** | `Ajusta la intensidad del desenfoque del fondo para mejorar la legibilidad` (el desenfoque se oculta y vuelve en vivo al ajustar) |
| **OPACIDAD DEL FONDO** | `Controla la transparencia del fondo de la ventana del lanzador` |
| **Intensidad de cristal** | Fuerza del efecto de vidrio esmerilado de los paneles |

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
| **Mostrar icono en la barra de tareas** | Muestra CyberLauncher en la barra de tareas de Windows. |
| **Avisos de actualización** | Notifica cuando hay una versión nueva. |
| **Alertas de salud del sistema** | Configura los avisos de memoria RAM y espacio en disco. |

---

## ASISTENTE CYBERBOT

**Asistente CyberBot integrado** controla el compañero dentro del lanzador. **CyberBot flotante** habilita de forma independiente el buscador de accesos del escritorio y su atajo. Consulta [Compañero](Companion-es) para los avisos y demás preferencias.

---

## RESPALDO Y DATOS (`Gestiona copias de configuración, almacenamiento de datos y optimización de caché`)

Las copias automáticas, la exportación e importación manual, la retención y la restauración están documentadas en [Copias de seguridad](Backup-es).
| Sección | Contenido |
|---|---|
| **COPIAS DE SEGURIDAD** | `Exportar configuración` (`Guarda tus apps y ajustes en un archivo JSON`) / `Importar configuración` (`Restaura una copia de ajustes anterior (.json)`): cubre apps (con iconos personalizados incrustados), categorías, favoritos, barra, tema (incluidos fondos personalizados), atajos, ajustes del lanzador, configuración del indexador y tareas programadas |
| **MANTENIMIENTO DE CACHÉ → MANTENIMIENTO DE ICONOS** | `Actualizar todos los iconos` (`Vuelve a extraer iconos de aplicaciones modificadas o actualizadas y elimina archivos huérfanos de la caché en disco`, `¡Iconos actualizados! ({count} renovados, {cleaned} huérfanos eliminados)`) + `COMPROBAR ICONOS AL INICIAR AUTOMÁTICAMENTE` (renovación silenciosa en segundo plano) + `VERIFICAR ACCESOS ROTOS AL INICIAR` (comprueba en segundo plano si los destinos detrás de tus accesos, incluidos los paquetes de la Microsoft Store, siguen disponibles y avisa con sus nombres) |
| **ALMACENAMIENTO Y DIAGNÓSTICO** | Información de la carpeta de datos y diagnóstico (se complementa con `Acerca de → Copiar diagnóstico`) |
| **Accesos directos de Windows por defecto** | `Añade accesos a utilidades esenciales de Windows (Calculadora, Paint, Configuración, Explorador de archivos, PowerShell Admin, etc.) a la barra y a favoritos` — botón `Restaurar accesos` |
| **RESTABLECIMIENTO DE FÁBRICA** | `Restablecer ajustes` devuelve los valores iniciales (idioma, atajos, monitor, escala de tarjetas, apariencia, inicio/ocultamiento, reloj y métricas del pie, alertas, respaldos y CyberBot) y abre una confirmación donde también puedes reiniciar accesos, categorías, favoritos e historial |

---


## BUSCADOR (`Motor híbrido de indexación de sistema de archivos y accesos directos`)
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

> **RESTABLECIMIENTO DE FÁBRICA** en **RESPALDO Y DATOS** restaura los ajustes (con opción de reiniciar también accesos, categorías, favoritos e historial). Otros reinicios son por área:

| Destino | Cómo |
|---|---|
| Atajo de activación | `Restablecer atajo por defecto (Alt+Shift+L)` |
| MÁS USADOS | Clic derecho en el panel → `Reiniciar más usados` (confirmación) |
| MÁS RECIENTES | Clic derecho en el panel → `Reiniciar más recientes`; por elemento `Quitar de recientes` |
| Historial de ejecuciones | HUD de historial → `BORRAR MEMORIA` |
| Ranura de fondo personalizado | `Quitar imagen personalizada` (X en la 4.ª miniatura) |
| Utilidades de Windows en barra y favoritos | `Restaurar accesos` (Copias y datos) |
| Borrado completo | Exporta primero si hace falta, cierra la app, borra `cyber-launcher-config.json` (+ `indexer_settings.json`, `icon-cache/`) y reinicia |
