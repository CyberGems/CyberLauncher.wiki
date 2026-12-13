[English](Launch-and-Search) · **Español**

# Lanzamiento y búsqueda

CyberLauncher ofrece apertura instantánea de aplicaciones con búsqueda difusa, indexación de archivos en todo el sistema y dos alcances de búsqueda (Cyber / Sistema).

![Terminal integrada Cyber Terminal en CyberLauncher ejecutando comandos de PowerShell y pruebas dentro del espacio de trabajo](images/terminal-es.png)

*Cyber Terminal integrada (`Ctrl+J`) con sesiones persistentes de PowerShell o CMD dentro del lanzador.*

El texto de ayuda del cuadro de búsqueda refleja el alcance activo; `Tab` alterna entre ellos:

| Alcance | Texto de ayuda | Alternar alcance |
|---|---|---|
| Lanzador (Cyber) | `Buscar en CyberLauncher...` | `Tab` pasa a la búsqueda de Sistema |
| Sistema | `Buscar en todo el sistema...` | `Tab` vuelve a la búsqueda del Lanzador |

Navegación: `↑↓ navegar  ·  ←→ menú  ·  Ctrl+←/→ filtrar  ·  Intro abrir  ·  Esc cierra el menú`.

---

## Búsqueda difusa

### Cómo funciona
A medida que escribes en el cuadro de búsqueda:
- Los resultados se filtran al instante con coincidencia difusa
- No hace falta escribir el nombre exacto
- Coincide con nombres de apps, descripciones y rutas de archivos
- Los resultados se ordenan por relevancia y frecuencia de uso

### Funciones de búsqueda
| Función | Descripción |
|---|---|
| **Filtrado instantáneo** | Los resultados se actualizan con cada pulsación |
| **Coincidencia difusa** | «chr» coincide con «Chrome», «Chroma», etc. |
| **Orden por uso** | Las apps más usadas aparecen antes (ver Más usados / Más recientes) |
| **Búsqueda en varios campos** | Busca en nombre, descripción y ruta |

---

## Apertura de aplicaciones

### Abrir apps
- **Clic** — Haz clic en cualquier resultado para abrirlo
- **Intro** — Pulsa Intro para abrir el resultado resaltado
- **Flechas** — `↑↓` navega por los resultados, `←→` abre el menú del resultado, Intro lo abre
- **Esc** — Cierra el menú abierto / borra la búsqueda

### Tipos de app admitidos
| Tipo | Descripción |
|---|---|
| **Ejecutable (.exe)** | Aplicaciones estándar de Windows |
| **Accesos directos (.lnk)** | Accesos directos de Windows y elementos del menú Inicio |
| **Apps UWP / MSIX** | Apps de la Windows Store, abiertas mediante AUMID (ver más abajo) |
| **URL** | Los enlaces web se abren en el navegador predeterminado |
| **Archivos** | Los documentos se abren con el programa predeterminado |
| **Scripts** | `.bat`, `.cmd`, `.ps1`, `.msi` se pueden abrir desde los resultados |

### Ejecutar como administrador
Abre apps con privilegios elevados (solo ejecutables):
- Sitúa el cursor sobre un resultado ejecutable de la búsqueda del sistema (`.exe`, `.bat`, `.cmd`, `.ps1`, `.msi`, `.lnk`) y pulsa el botón de **escudo** que aparece
- O configura el modo administrador por app con el interruptor ámbar del panel Añadir / Editar
- Aparece el aviso de UAC para confirmar

---

## Búsqueda de archivos en todo el sistema

Pulsa `Tab` en el cuadro de búsqueda para entrar en el modo Sistema (`Buscar en todo el sistema...`). Pulsa `Tab` de nuevo para volver al Lanzador.

### Indexador
CyberLauncher incluye un motor de indexación de archivos híbrido:
- Rastrea el menú Inicio, Escritorio, Descargas y la carpeta de usuario
- Profundidad de escaneo configurable (más profunda = más espacio temporal en el primer uso)
- Opción de indexar la unidad del sistema
- Gestión de carpetas autorizadas
- Estado del motor (`SYSTEM ONLINE` / `DISABLED`) y contador de archivos indexados

### Ajustes del indexador (`Configuración → MOTOR DE BÚSQUEDA`)
| Opción | Descripción |
|---|---|
| **SERVICIO DE BÚSQUEDA INDEXADA** | Interruptor maestro de la búsqueda de archivos |
| **NIVEL DE PROFUNDIDAD** | Cuánto desciende en los directorios |
| **UNIDADES DEL SISTEMA DETECTADAS** | Unidades disponibles para indexación completa |
| **DIRECTORIOS AUTORIZADOS PARA INDEXAR** | Carpetas adicionales (`AÑADIR DIRECTORIO`) |
| **INCLUIR CARPETAS OCULTAS (DOTFILES)** | Muestra `.git`, `.codex`, etc. en los resultados |
| **INDEXAR DENTRO DE CARPETAS OCULTAS** | Las recorre recursivamente (mayor consumo de recursos) |

### Resultados de búsqueda de archivos
Los resultados del sistema se agrupan con filtros de tipo y recuentos: `MIXTO / PROGRAMAS / CARPETAS / ARCHIVOS` (`Ctrl+←/→` cambia de filtro, botón de ordenación unificada).

Cada fila muestra nombre, ruta, icono de tipo y carpeta. Acciones disponibles:
- **Abrir carpeta en el Explorador** (para carpetas) frente a **Abrir ubicación del archivo** (para archivos), con tooltips diferenciados
- **Añadir a CyberLauncher** — importa el archivo a tu biblioteca
- Un clic lo abre con el programa predeterminado

---

## Apps UWP / Windows Store

### Compatibilidad nativa
CyberLauncher detecta las apps UWP / MSIX instaladas y las importa como accesos:
- Descubrimiento automático de las apps de la Store instaladas (p. ej., WhatsApp, Xbox, Terminal)
- Iconos extraídos de los manifiestos, incluidos `VisualElementsManifest` e iconos complementarios
- Iconos limpios, sin insignias de acceso directo ni ventana genérica de respaldo
- Apertura basada en AUMID

### Diálogo de importación
Abre **Importar apps de Microsoft Store** desde cualquiera de estas entradas:

- El botón de paquete en la barra de título.
- `Más opciones (⋯) → Importar apps de Microsoft Store`.
- La Paleta de comandos (`Ctrl+K`).
- El banner del panel Añadir (`Agrega accesos a apps instaladas, como WhatsApp y Spotify`).

El diálogo lista las apps instaladas en este equipo.

| Elemento | Descripción |
|---|---|
| **Ver apps instaladas** | Carga la lista de apps de la Store instaladas |
| **Cuadro de búsqueda** | `Buscar apps instaladas` filtra la lista |
| **Selector de categoría** | Elige la categoría de destino; la elección se recuerda durante la sesión |
| **Importar** | Agrega las apps seleccionadas y fusiona duplicados con un acceso existente |

Si un paquete de la Store desaparece después, el acceso muestra un diálogo de recuperación que abre Microsoft Store para volver a buscar la app o eliminar el acceso.

> La antigua pestaña `ESCÁNER WS` de Configuración ya no existe. La importación de la Store pasó a este diálogo independiente.

### Funciones UWP
- Iconos completos mediante extracción del manifiesto
- Apertura mediante Application User Model ID (AUMID)
- Compatibilidad con apps empaquetadas MSIX

---

## Cyber Terminal

Abre una sesión real de PowerShell / CMD dentro del panel. Ábrela con `Ctrl+J`, el botón de terminal de la barra superior, `Más opciones (⋯) → Cyber Terminal` o la Paleta de comandos (`Ctrl+K`). Ciérrala con `Ctrl+J` de nuevo o con `Alt+Q`.

### Sesiones
- Sesiones PTY persistentes con shells reales: **PowerShell** / **CMD**, intercambiables desde la barra o con `Alt+1` / `Alt+2`
- Todo lo que escribes va al shell: comandos nativos, argumentos, tuberías, scripts por lotes y programas interactivos
- Historial nativo del shell con `↑` / `↓`
- `Alt+I` interrumpe el comando en primer plano (como `Ctrl+C`)
- `Alt+C` / `Alt+V` copiar / pegar; `Ctrl+Shift+C` / `Ctrl+Shift+V` copiar selección / pegar
- `Alt+O` abre la carpeta de la sesión en el Explorador; `Alt+E` abre una terminal externa en la carpeta actual
- `Alt+L` limpia la pantalla; `Alt+R` reinicia una sesión finalizada
- `Esc` envía Escape al shell

### Ejemplos
```
notepad
calc
dir
git status
```

Se ejecutan exactamente igual que en una ventana independiente de PowerShell o CMD.

---

## Resultados de búsqueda

### Tarjetas de resultado
Cada resultado muestra:
- Icono de la app
- Nombre de la app
- Descripción o ruta del archivo
- Insignia de categoría
- Indicador de favorito

### Acciones de resultado
| Acción | Descripción |
|---|---|
| **Abrir** | Abre la app o el archivo |
| **Ejecutar como administrador** | Solo ejecutables, con privilegios elevados |
| **Abrir ubicación** | Muestra el archivo en el Explorador |
| **Añadir a favoritos** | Ancla a favoritos |
| **Añadir a la barra inferior** | Ancla a la barra inferior del lanzador |

---

## Ordenación por uso

### Aprendizaje
CyberLauncher aprende de tu uso:
- Las apps que abres a menudo suben de posición (panel Más usados)
- Las aperturas recientes reciben un impulso (panel Más recientes)
- Se adapta a tu forma de trabajar con el tiempo

### Ajuste manual
- Ancla favoritos para que aparezcan siempre arriba
- Categorías personalizadas para organizarte
- Reordena la barra inferior arrastrando
- Reinicios desde el menú contextual: `Reiniciar más usados` / `Reiniciar más recientes`, o `Quitar de recientes` por elemento
