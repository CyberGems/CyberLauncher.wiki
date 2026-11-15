[English](Activation) · **Español**

# Activación

CyberLauncher ofrece varias formas de invocar el lanzador: atajo global, atajos por app, esquinas activas, compatibilidad con varios monitores y la bandeja del sistema.

---

## Atajo global

### Atajo por defecto
Pulsa `Alt+Shift+L` para mostrar u ocultar el lanzador desde cualquier aplicación.

### Personalizar el atajo
1. Ve a `Configuración → GENERAL → ATAJO DE ACTIVACIÓN`
2. Haz clic en el campo del atajo (`Pulsa la combinación de teclas...`)
3. Pulsa la combinación que quieras
4. Se guarda automáticamente; usa `Restablecer atajo por defecto (Alt+Shift+L)` para volver atrás

### Recomendaciones
- Incluye al menos un modificador (Alt, Ctrl, Shift) para no chocar con la escritura
- Algunas combinaciones están reservadas por Windows o por otras apps; elige otra si falla el registro

### Atajos globales por app
Cada acceso puede tener su propio atajo de sistema:
1. Abre el panel Añadir / Editar de la app
2. Asígnale un atajo personalizado
3. CyberLauncher lo registra mediante `globalShortcut` de Electron, así que funciona desde cualquier aplicación en cualquier momento

---

## Esquinas activas

### Cómo funcionan
Lleva el cursor a una esquina activada de la pantalla para invocar el lanzador:
- Sin necesidad de teclado
- La detección se limita al monitor activo (v1.9.x)
- Activación estabilizada con re-ocultado seguro (sin alternancias accidentales)

### Configuración (`Configuración → GENERAL → ACTIVACIÓN POR ESQUINAS DE PANTALLA`)
| Opción | Descripción |
|---|---|
| **Esquinas activas** | Selecciona una o más esquinas (`Selecciona una o más esquinas de pantalla para activar el lanzador al situar el cursor`) |
| **Retardo de activación** | Milisegundos antes de activarse (`Evita activaciones accidentales`) |

Valores sugeridos: `0 ms` instantáneo, ~`200 ms` retardo corto, ~`500 ms` más permisivo. Después de abrir una app desde una esquina, se puede volver a entrar en ella y el panel derecho se pliega (flujo v1.9.x).

---

## Compatibilidad con varios monitores

### Selección de pantalla (`Configuración → GENERAL → MONITOR DE PANTALLA`)
| Opción | Descripción |
|---|---|
| **Monitor concreto** | Ancla el lanzador a una pantalla |
| **Seguir cursor** | `Ancla un monitor o elige Seguir cursor para abrir donde actives (atajo, esquina o bandeja)` |

### Modo Seguir cursor
El lanzador aparece en el monitor donde esté el cursor:
- Se invoca por atajo, esquina activa o bandeja en cualquier monitor
- El lanzador se abre en esa pantalla
- Ideal para flujos de trabajo con varios monitores

---

## Ocultado automático

Dos interruptores independientes (`Configuración → GENERAL` / `Configuración → SISTEMA`):

| Opción | Descripción |
|---|---|
| **Ocultar al hacer clic en el fondo** | `Al hacer clic en el fondo del lanzador se oculta automáticamente en la bandeja del sistema` |
| **Ocultar al perder el foco** | `Oculta el lanzador al instante al hacer clic fuera de su ventana` / `Al hacer clic fuera de la ventana del lanzador se minimiza automáticamente` (desactivado por defecto en instalaciones nuevas) |
| **Reiniciar estado de la vista al abrir** | `Al abrir el lanzador, borra búsqueda/filtro/desplazamiento y pone la categoría en 'Todo' (una vez por apertura)` |

### Mantener visible
Para que el lanzador siga visible:
- Anclarlo (botón de anclar → `Anclar ventana (mantener encima)`; desanclar → `No mantener encima`)
- O desactiva ambos interruptores de ocultado; útil como referencia o para monitorizar
- Los diálogos modales (Añadir / Editar, Configuración, consejo de anclaje en bandeja) bloquean temporalmente el ocultado por pérdida de foco

---

## Instancia única y bandeja del sistema

### Comportamiento
Solo se ejecuta una instancia de CyberLauncher:
- Una segunda apertura enfoca la ventana existente
- Al cambiar de app, el lanzador se oculta en la bandeja (ocultado por pérdida de foco)
- El botón de minimizar lo envía a la bandeja (`Minimizar a la bandeja del sistema`)

### Menú de la bandeja (v1.9.x)
Clic derecho en el icono de la bandeja (ICO nativo multiresolución, nítido en HiDPI):
- **Cabecera de marca** con el icono de la app
- Submenú **Más recientes**, que refleja la lista `MÁS RECIENTES` del panel principal
- Acciones Nuevo acceso / Configuración / Acerca de
- Submenú **Ayuda**: Documentación y Wiki, FAQ, Historial de cambios, Sitio web
- **Donar**, comprobación de actualizaciones y Salir

### Mantener visible el icono de la bandeja
Windows oculta los iconos nuevos detrás del desbordamiento (`^`). CyberLauncher ayuda:
- Consejo del primer inicio: `Mantén CyberLauncher visible en la bandeja, Windows oculta los iconos nuevos detrás del desbordamiento (^) — Arrastra CyberLauncher a la barra de tareas o anclalo en Configuración de Windows` (`Entendido` / `No mostrar de nuevo` / `Abrir Configuración de Windows`)
- Tarjeta `Configuración → SISTEMA → Anclar icono en la bandeja del sistema de Windows` (`Recomienda y abre la configuración de Windows para mantener el icono siempre visible junto al reloj`) con el botón `Abrir Configuración`
- El botón ejecuta el auxiliar nativo incluido `open-taskbar-settings.exe` (UI Automation en C#, con respaldo `ms-settings:taskbar`) para abrir directamente la configuración anidada de iconos de la barra de tareas

---

## Opciones de inicio

### Abrir con Windows
- `Configuración → SISTEMA → ABRIR AUTOMÁTICAMENTE CON WINDOWS` (`Abre CyberLauncher automáticamente al iniciar sesión en Windows`)
- Alternativa: Configuración de Windows → Aplicaciones → Inicio

### Iniciar minimizado
- `Configuración → SISTEMA → INICIAR MINIMIZADO` (`Al abrir con Windows, va a la bandeja sin mostrar la ventana`)
- Accede desde la bandeja del sistema o con el atajo global; reduce el impacto visual al arrancar
