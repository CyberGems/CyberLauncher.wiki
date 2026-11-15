[English](Keyboard-Shortcuts) · **Español**

# Atajos de teclado

Referencia completa de los atajos de CyberLauncher, verificada contra v1.15.0 (manejadores de teclas de `src/App.tsx` + `search_nav_hint`).

Regla general: `Ctrl` también funciona como `Cmd` donde procede; los dígitos del teclado numérico sirven para los atajos numéricos.

---

## Global (funciona desde cualquier aplicación)

| Atajo | Acción | Configurable |
|---|---|---|
| **Alt+Shift+L** | Muestra u oculta el lanzador | Sí (`Configuración → GENERAL → ATAJO DE ACTIVACIÓN`) |
| **Alt+Shift+B** | Abre la paleta de comandos de CyberBot | Sí (`Configuración → CYBERBOT → ATAJO DE CYBERBOT`) |
| **Atajo por app** | Abre esa app concreta desde cualquier lugar | Sí, por acceso (panel Añadir / Editar → campo de atajo, registrado mediante `globalShortcut`) |

Ejemplos: `Alt+Shift+C` → Chrome, `Alt+Shift+V` → VS Code, `Alt+Shift+T` → Terminal.

---

## Paleta de comandos y navegación

| Atajo | Acción |
|---|---|
| **Ctrl+K** | Abre la Paleta de comandos (busca acciones, alterna vistas, abre ajustes) |
| **Ctrl+Shift+B** | Alterna la barra lateral izquierda (pliega / despliega el raíl de iconos de categorías) |
| **Ctrl+B** | Alterna la barra lateral derecha (pliega / despliega el panel de más usados) |
| **Ctrl+,** | Abre el modal de Configuración |
| **Ctrl+.** | Abre el menú Más opciones |
| **F10** | Alterna el menú Más opciones |
| **Ctrl+P** | Alterna Siempre encima (anclar / desanclar) |
| **Ctrl+M** | Minimiza / oculta en la bandeja |
| **F1** | Abre el diálogo Acerca de |

---

## Búsqueda y resultados

| Atajo | Acción |
|---|---|
| **Escribir** | Filtra la biblioteca al instante con coincidencia difusa |
| **↑ / ↓** | Navega por los resultados |
| **← / →** | Abre o recorre el menú del resultado |
| **Ctrl+← / Ctrl+→** | Cambia el filtro de tipo (`MIXTO / PROGRAMAS / CARPETAS / ARCHIVOS`) |
| **Intro** | Abre el resultado resaltado / ejecuta el comando de terminal / confirma el modal abierto |
| **Esc** | Cierra primero el menú, después borra la búsqueda y por último oculta el lanzador (cadena de prioridad) |
| **Tab** | Entra en la búsqueda de Sistema (`Buscar en todo el sistema...`); púlsalo de nuevo para volver al Lanzador |
| **Ctrl+F** | Enfoca el cuadro de búsqueda y selecciona su contenido |
| **Retroceso** | Borra un carácter; con Cyber Terminal abierta, las teclas van al shell |

Pista durante la búsqueda: `↑↓ navegar  ·  ←→ menú  ·  Ctrl+←/→ filtrar  ·  Intro abrir  ·  Esc cierra el menú`.

---

## Categorías y vista

| Atajo | Acción |
|---|---|
| **Alt+1 … Alt+9** | Salta a la categoría de la barra lateral por posición |
| **Alt+0** | Salta a Sin categoría |
| **Ctrl+N** o **Alt++** | Nuevo acceso (abre el panel Añadir) |
| **Ctrl+Shift+N** | Nueva categoría (abre el modal `Nueva categoría`) |
| **Ctrl+1** o **Ctrl+G** | Vista de cuadrícula |
| **Ctrl+2** o **Ctrl+L** | Vista de lista |

(El `+` junto a Añadir categoría también indica `Ctrl+Shift+N`.)

---

## Alternancias de HUD y monitorización

| Atajo | Acción |
|---|---|
| **Ctrl+H** | Alterna el HUD del sistema (CPU, RAM, disco) |
| **Ctrl+D** | Alterna el HUD de almacenamiento |
| **Ctrl+T** | Alterna el HUD del reloj |
| **Ctrl+U** | Abre el aviso de actualización / Acerca de |

---

## Cyber Terminal (Ctrl+J)

| Atajo | Acción |
|---|---|
| **Ctrl+J** | Abre / cierra Cyber Terminal (también: botón de terminal de la barra superior, `Más opciones (⋯) → Cyber Terminal` o la Paleta de comandos) |
| **Intro** | Envía la línea de comandos al shell activo |
| **↑ / ↓** | Recorre el historial propio del shell |
| **Alt+1 / Alt+2** | Cambia a PowerShell / CMD |
| **Alt+I** | Interrumpe el comando en primer plano (Ctrl+C) |
| **Alt+C / Alt+V** | Copiar / pegar |
| **Ctrl+Shift+C / Ctrl+Shift+V** | Copiar selección / pegar |
| **Alt+O** | Abre la carpeta de la sesión en el Explorador |
| **Alt+E** | Abre una terminal externa en la carpeta actual |
| **Alt+L** | Limpia la pantalla |
| **Alt+R** | Reinicia una sesión finalizada |
| **Alt+Q** | Cierra Cyber Terminal |
| **Esc** | Envía Escape al shell |

Todo lo que escribes va a una sesión real de PowerShell / CMD (PTY). Consulta [Lanzamiento y búsqueda](Launch-and-Search-es).

---

## Ventana y menús

| Atajo | Acción |
|---|---|
| **Esc** | Cierra el menú o diálogo abierto → deselecciona → borra la búsqueda → oculta en la bandeja |
| **Intro** (con modal abierto) | Confirma: crear categoría, guardar categoría, eliminar categoría, reiniciar lista o enviar el formulario de app |
| **Clic en el fondo** | Oculta en la bandeja (si `Ocultar al hacer clic en el fondo` está activado) |
| **Clic fuera** | Minimiza (si `Ocultar al perder el foco` está activado) |

---

## Personalizar el atajo de activación

### Cómo cambiarlo
1. Ve a `Configuración → GENERAL → ATAJO DE ACTIVACIÓN`
2. Haz clic en el campo del atajo (`Pulsa la combinación de teclas...`)
3. Pulsa la combinación que quieras (se guarda automáticamente)
4. `Restablecer atajo por defecto (Alt+Shift+L)` lo devuelve a su valor inicial

### Recomendaciones
- Incluye al menos un modificador (Alt, Ctrl, Shift) para no chocar con la escritura
- Evita combinaciones reservadas por Windows u otras apps (p. ej., `Alt+Espacio` abre el menú de la ventana)
- `Ctrl+Espacio` suele ser una alternativa sin conflictos; el `Alt+Shift+L` por defecto rara vez los tiene
