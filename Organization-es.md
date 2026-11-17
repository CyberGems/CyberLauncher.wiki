[English](Organization) · **Español**

# Organización

CyberLauncher ofrece herramientas de organización flexibles: categorías con colores, favoritos, anclajes a la barra inferior, historial Más usados / Más recientes y reordenación arrastrando.

---

## Categorías

### Categorías integradas
| Categoría | Descripción |
|---|---|
| **Todo** | Todos los accesos registrados (entrada del sistema anclada, no se puede editar ni borrar) |
| **Sin categoría** | Destino por defecto de las importaciones nuevas (`Alt+0`, no se puede editar ni borrar) |
| **FAVORITOS** | Accesos favoritos anclados (sección plegable del panel principal) |
| **TODO** | Biblioteca completa (sección del panel principal con icono `LayoutGrid`, o punto de color al filtrar una categoría) |
| **MÁS USADOS** | Ordenadas por número total de aperturas, con reinicio desde el menú contextual |
| **MÁS RECIENTES** | Ordenadas por última apertura, con quitar por elemento y reinicio de lista |

Las categorías de usuario tienen atajos de marcación rápida: `Alt+1` … `Alt+9` (en el orden de la barra lateral), `Alt+0` para Sin categoría.

### Categorías personalizadas
Crea las tuyas (tooltip `Añadir categoría` / botón de la barra lateral):
1. Haz clic en **Añadir categoría**
2. Escribe un nombre en el modal `Nueva categoría`
3. Pulsa **Crear categoría** (`Categoría "X" creada correctamente`)
4. Asígnale apps desde el panel Añadir / Editar

### Colores de categoría
Cada categoría de usuario tiene un color (`Editar categoría → COLOR → Guardar`):
- Identificación visual en la barra lateral
- Insignias de resultado con el color de la categoría
- Selector de color personalizado

### Gestionar categorías
Haz clic derecho en una categoría de la barra lateral:
| Acción | Descripción |
|---|---|
| **Editar categoría** | Renombra y cambia el color (modal `Editar categoría`) |
| **Eliminar categoría** | Diálogo de confirmación (`¿Eliminar categoría?`); las apps asignadas pasan a **Sin categoría** (`Categoría "X" eliminada`) |

> `Todas` y `Sin categoría` no se pueden editar ni eliminar (su menú contextual está desactivado).

---

## Favoritos

### Añadir favoritos
Ancla apps para acceder rápido:
- Clic derecho en la app → **Anclar a Favoritos de CyberLauncher**
- O activa el indicador de favorito en la tarjeta de resultado
- Los favoritos aparecen en la sección FAVORITOS y van primero en la búsqueda

### Comportamiento de los favoritos
- Siempre aparecen primero en la búsqueda
- Sección **FAVORITOS** dedicada en el panel principal: haz clic en su cabecera `★ FAVORITOS` para contraerla o expandirla discretamente (mostrando el contador solo cuando está contraída, persistido entre sesiones)
- Se conservan entre sesiones (en `%APPDATA%/CyberLauncher/cyber-launcher-config.json`)
- Se pueden llevar a otro equipo con `Configuración → COPIAS Y DATOS → Exportar / Importar` (incrustando iconos personalizados y fondos locales)

---

## Barra inferior del lanzador

> No confundir con la barra de tareas de Windows. Esta es la barra inferior propia de CyberLauncher con apps ancladas.

### Anclar
| Acción | Descripción |
|---|---|
| **Anclar** | Clic derecho en la app → **Anclar a la barra de CyberLauncher** |
| **Desanclar** | Clic derecho en el elemento → Quitar |
| **Reordenar** | Arrastra los elementos para cambiar el orden |
| **Abrir** | Haz clic para abrir la app |

### Ajustes relacionados
| Opción | Descripción |
|---|---|
| **Mostrar icono en la bandeja del sistema** (`Configuración → GENERAL`) | Muestra el icono de CyberLauncher en la bandeja del sistema de Windows, aparte de la barra inferior del lanzador |
| **Accesos directos de Windows por defecto** (`Configuración`, `Restaurar accesos`) | Añade utilidades esenciales de Windows (Calculadora, Paint, Configuración, Explorador de archivos, PowerShell Admin, etc.) a la barra inferior y a favoritos (`Accesos directos de Windows restaurados correctamente`) |

---

## Arrastrar y soltar

### Añadir apps arrastrando
Arrastra archivos del Explorador sobre la ventana del lanzador (`SUELTA PARA AÑADIR APP`):
- Archivos `.exe`: se extraen automáticamente la información y el icono
- Archivos `.lnk`: se resuelve el destino del acceso directo y se importa

> Las carpetas no se pueden añadir arrastrando. Para incluirlas en la búsqueda, autorízalas en `Configuración → MOTOR DE BÚSQUEDA → DIRECTORIOS AUTORIZADOS PARA INDEXAR`.

### Reordenar
Arrastra para cambiar el orden:
- **Reordenación fluida en vivo**: reajuste animado en tiempo real de los elementos de la barra inferior y los favoritos
- Respuesta visual del cursor (`grabbing`) y protección contra clics fuera de zona

---

## Paneles

### Barra lateral izquierda
- Lista de categorías con atajos de marcación rápida (`Alt+1…9`, `Alt+0`)
- **Modo raíl plegable**: se reduce a una barra de iconos de 52 px con `Ctrl+Shift+B` o al pasar el ratón, con transiciones suaves de máscara de fundido
- Bloque de estadísticas plegable (`Mostrar / Ocultar estadísticas`): total de apps registradas, categorías y aperturas

### Panel principal
Secciones: **FAVORITOS / TODO / MÁS USADOS / MÁS RECIENTES**, con:
- Vista de cuadrícula (`Ctrl+1`) / Vista de lista (`Ctrl+2`)
- Alternancia de ordenación A–Z / Z–A (`Orden: A-Z (clic para Z-A)`)

### Panel derecho
- Plegable con `Ocultar panel derecho` / `Mostrar panel derecho`
- Se pliega solo tras abrir una app mediante el flujo de reentrada de esquinas activas (v1.9.x)

### Paneles redimensionables
Arrastra los bordes divisores de 2 px (cursor `col-resize`) para ajustar:
- El ancho de la barra lateral de categorías
- El ancho del panel de más usados

### Pie (barra inferior)
Muestra el tiempo de actividad del sistema, el contador de aperturas (**últimas 24 horas**, no el día natural) y la fecha y hora. Cada segmento tiene menú contextual:
- `Ocultar tiempo de actividad` / `Ocultar contador de aperturas` / `Ocultar fecha y hora`
- `Ajustes del pie...` salta a los interruptores correspondientes de `Configuración → SISTEMA` (`Mostrar tiempo de actividad en el pie`, `Mostrar contador de aperturas en el pie`, `Mostrar fecha y hora en el pie`)

---

## Importar / Exportar

### Exportar configuración
Haz una copia de tu configuración:
1. Ve a `Configuración → COPIAS Y DATOS`
2. En `Exportar configuración` (`Guarda tus apps y ajustes en un archivo JSON`) pulsa **Exportar**
3. Elige la ubicación de guardado

### Importar configuración
Restaura desde una copia:
1. Ve a `Configuración → COPIAS Y DATOS`
2. En `Importar configuración` (`Restaura una copia de ajustes anterior (.json)`) pulsa **Importar**
3. Selecciona el archivo exportado; se restaura toda la organización

### Formato de exportación
- Un único archivo JSON elegido en un diálogo de guardado (nombre por defecto `cyber-launcher-backup-AAAA-MM-DD.json`)
- Cubre apps (con iconos personalizados incrustados), categorías, favoritos, anclajes de la barra, ajustes de tema (incluidos fondos personalizados), atajos, ajustes del lanzador, configuración del indexador y tareas programadas. Nota: la configuración del indexador y las tareas programadas se incluyen en la exportación a partir de la próxima versión; la exportación de v1.15.0 aún no las incluye
- Las cuentas atrás de las tareas programadas se reanudan en la siguiente apertura tras una restauración
- Legible, editable a mano y compartible entre equipos

La misma pestaña aloja también las secciones `MANTENIMIENTO DE CACHÉ` (caché de iconos) y `ALMACENAMIENTO Y DIAGNÓSTICO`.
