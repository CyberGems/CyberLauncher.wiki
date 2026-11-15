[English](Launch-and-Search) · **Español**

# Lanzamiento y búsqueda

CyberLauncher ofrece apertura instantánea de aplicaciones con búsqueda difusa, indexación de archivos en todo el sistema y varios modos de lanzamiento (Lanzador / Sistema / Terminal).

Las pistas del cuadro de búsqueda rotan automáticamente:

| Modo | Texto de ayuda | Pista |
|---|---|---|
| Lanzador (normal) | `Buscar en CyberLauncher...` | `'>' Terminal  •  [Tab] Sistema` |
| Sistema (`Tab`) | `Buscar en todo el sistema...` | `[Tab] Volver al Lanzador` |
| Terminal (`>`) | `Escribe un comando... (dir, sys, help)` | `[Intro] Ejecutar  •  [Esc] Salir` |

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
- Acción de menú contextual **Ejecutar como administrador**, disponible solo para tipos ejecutables (`.exe`, `.bat`, `.cmd`, `.ps1`, `.msi`, `.lnk`), nunca para carpetas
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
CyberLauncher detecta apps UWP / MSIX (`Configuración → ESCÁNER WS`):
- Descubrimiento automático de las apps de la Store instaladas (p. ej., WhatsApp, Xbox, Terminal)
- Iconos extraídos de los manifiestos, incluidos `VisualElementsManifest` e iconos complementarios
- Iconos limpios, sin insignias de acceso directo ni ventana genérica de respaldo
- Apertura basada en AUMID

### Escáner WS
| Elemento | Descripción |
|---|---|
| **ESCANEAR WINDOWS STORE** | Lanza el descubrimiento manualmente |
| **Cuadro de búsqueda** | `Buscar en la Windows Store...` |
| **Registro de resultados** | Lista a altura completa con el registro del escaneo (`Iniciando escaneo de aplicaciones de la Windows Store...` / `Escaneo completado correctamente`) |

> Consejo: el banner del panel Añadir `¿Buscas apps de la Windows Store? / Detecta e importa automáticamente apps como WhatsApp, Xbox, Terminal, etc.` (botón `Abrir escáner WS`) abre el escáner directamente.

### Funciones UWP
- Iconos completos mediante extracción del manifiesto
- Apertura mediante Application User Model ID (AUMID)
- Compatibilidad con apps empaquetadas MSIX

---

## Cyber Terminal (modo consola)

Escribe `>` en el cuadro de búsqueda para entrar en el modo Terminal (`Escribe un comando... (dir, sys, help)`). También está disponible en `Más opciones (⋯) → Cyber Terminal`.

### Comandos de shell
- Directorio de trabajo (CWD) persistente entre comandos
- Motor de doble shell: **PowerShell** / **CMD** intercambiables
- Ejecuta cualquier comando de shell, script por lotes o comando del sistema de Windows
- Navegación `cd` corregida (`cd ..`, `cd C:\ruta`, `D:`), con el prompt separado de la salida

### Comandos integrados
Escribe `help` dentro de la terminal para ver la lista interactiva:
```
help     — Muestra la ayuda interactiva de comandos
clear    — Borra los registros de pantalla
cd       — Cambia de carpeta (p. ej. cd .., cd C:\ruta, D:)
explorer — Abre el Explorador de Windows en la carpeta actual
wt       — Abre Windows Terminal / PowerShell externo en la ruta activa
sys      — Muestra métricas del sistema (CPU, RAM, tiempo de actividad)
apps     — Muestra el recuento y resumen de accesos configurados
dir      — Lista el contenido del directorio
```

### Ejemplos
```
> notepad
> calc
> dir
> sys
> help
```

### Funciones
- Historial de comandos con las flechas `↑/↓`
- Botones `COPIAR SALIDA`, `LIMPIAR PANTALLA` y de finalización de proceso
- Botón `Abrir terminal externa (wt)`
- `[Intro] Ejecutar  •  [Esc] Salir` (`Retroceso` con la entrada vacía también sale)
- Gestión de errores con respuesta al usuario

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
