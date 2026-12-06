[English](Backup) · **Español**

# Copias de seguridad

CyberLauncher combina un motor de copias automáticas programadas con exportación e importación manual en JSON, ambos en **Configuración → RESPALDO Y DATOS**.

Una restauración recupera:

- Apps, categorías, favoritos, la barra de tareas, el tema, los atajos, los ajustes del lanzador, la configuración del indexador y las tareas programadas.
- Los iconos personalizados y los fondos incrustados en el archivo, así que un PC nuevo puede quedar como el anterior con una sola importación.

## Copias automáticas

| Ajuste | Valores / Predeterminado |
|---|---|
| **Activar copias automáticas** | Interruptor |
| **Intervalo de copia** | 6, 12, 24 o 168 horas (24 horas por defecto) |
| **Copias a conservar** | 1, 3, 5 o 7 copias; 3 por defecto |
| **Carpeta de destino** | Selector de carpeta personalizada con restablecimiento rápido a la predeterminada |

- **Ubicación**: las instantáneas se guardan en `%APPDATA%/CyberLauncher/backups`
- **Rotación**: las instantáneas anteriores se conservan hasta el límite y las más antiguas se eliminan
- **Restaurar**: restauración con un clic desde cualquier instantánea automática anterior

## Exportar configuración

1. Ve a `Configuración → RESPALDO Y DATOS`
2. En `Exportar configuración` (`Guarda tus apps y ajustes en un archivo JSON`) pulsa **Exportar**
3. Elige dónde guardar

## Importar configuración

1. Ve a `Configuración → RESPALDO Y DATOS`
2. En `Importar configuración` (`Restaura una copia de ajustes anterior (.json)`) pulsa **Importar**
3. Selecciona el archivo exportado; toda la organización se restaura

## Idioma y nombres personalizados

Los respaldos conservan el idioma de interfaz elegido. Las exportaciones antiguas en inglés y español siguen siendo compatibles junto con las seis opciones actuales. Cambiar de idioma o restaurar un respaldo preserva nombres personalizados de apps y categorías, identificadores, relaciones, rutas y referencias de favoritos y barra de tareas.

Si el respaldo no incluye un idioma válido, se conserva la elección actual válida. Sin ella, se usa el idioma del sistema y después el inglés. Cambiar de idioma no traduce el contenido del usuario. Consulta [Idiomas y localización](Languages-and-Localization-es) para conocer los límites de revisión.

## Formato de exportación

- Un único archivo JSON elegido en un diálogo de guardado, con el nombre predeterminado `cyber-launcher-backup-YYYY-MM-DD.json`
- Cubre apps (con sus iconos personalizados incrustados), categorías, favoritos, anclajes de la barra de tareas, ajustes de tema (incluidos fondos personalizados), atajos, ajustes del lanzador, configuración del indexador y tareas programadas
- Las cuentas atrás de las tareas programadas se reanudan en el siguiente arranque tras una restauración
- Legible, editable a mano y compartible entre equipos

La misma pestaña incluye `MANTENIMIENTO DE CACHÉ` (caché de iconos) y `ALMACENAMIENTO Y DIAGNÓSTICO`. Consulta [Configuración](Settings-es) para eso y [Organización](Organization-es) para saber qué restaura la exportación.

## Relacionado

- [Configuración](Settings-es) — todas las pestañas
- [Organización](Organization-es) — categorías, favoritos y barra de tareas
- [Sistema y monitorización](System-and-Monitoring-es) — tareas programadas incluidas en la exportación
