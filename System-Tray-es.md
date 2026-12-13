[English](System-Tray) · **Español**

# Bandeja del sistema

CyberLauncher es un lanzador que vive en la bandeja. El icono es a la vez la forma más rápida de invocar el lanzador y el punto de acceso a su propio menú.

![Menú en la bandeja del sistema de CyberLauncher con el interruptor del CyberBot flotante, accesos recientes, submenú de lanzamiento rápido, configuración, ayuda y salida](images/tray-menu-es.png)

*Menú de bandeja con tema personalizado, interruptor del CyberBot flotante, submenú de lanzamiento rápido, atajo visible y acceso directo a los ajustes.*

---

## Icono de la bandeja

- **Clic izquierdo**: alterna el lanzador, lo muestra si está oculto y lo oculta si está en pantalla.
- **Clic derecho**: abre el menú emergente propio de CyberLauncher, con estilo acrílico. Es una ventana propia del suite, no el menú nativo de Windows, y sigue el tema de la app.
- El icono es un ICO nativo multirresolución, así que se mantiene nítido en pantallas HiDPI.

---

## Menú

Es una ventana HTML, no un menú nativo: los submenús se abren como paneles laterales con retardo hover o un clic, se colocan según el borde del monitor y aceptan las flechas del teclado.

| Elemento | Acción |
|---|---|
| **Cabecera de marca** | Icono de la app y versión. Al hacer clic se abre **Acerca de CyberLauncher**. |
| **Línea de estado** | `En pantalla · Visible` o `En bandeja · Oculto`. |
| **Mostrar lanzador / Ocultar lanzador** | Alterna el lanzador. Junto al elemento se muestra el atajo de activación. |
| **Nuevo acceso...** | Abre el formulario de nuevo acceso directo. |
| **Configuración...** | Abre la configuración de CyberLauncher. |
| **Abrir CyberBot flotante / Ocultar CyberBot flotante** | Muestra u oculta el buscador de accesos del escritorio cuando el widget flotante está habilitado. Si tiene un atajo asignado, aparece junto al comando. |
| **Accesos recientes** | Los cuatro lanzamientos más recientes. Al seleccionar uno se vuelve a lanzar. |
| **Ver todos los recientes (n)** | Aparece solo cuando hay más de cuatro recientes. Abre un panel con hasta diez entradas. |
| **Ayuda** | Abre el panel de ayuda. |
| **Más de CyberGems** | Abre el panel del suite. |
| **Salir** | Cierra CyberLauncher. |

### Panel de ayuda

| Elemento | Acción |
|---|---|
| **Fijar icono a la barra de tareas...** | Ejecuta el asistente incluido que abre la configuración de iconos de la barra de tareas de Windows. |
| **Preguntas frecuentes** | Abre las FAQ del wiki. |
| **Registro de cambios** | Abre la lista de versiones. |
| **Sitio web oficial** | Abre cybergems.org. |
| **Donar** | Abre la sección de donaciones del repositorio. |
| **Acerca de CyberLauncher** | Abre el diálogo Acerca de. |
| **Buscar actualizaciones** | Busca una versión nueva a petición. |

---

## Mantener visible el icono

Windows oculta los iconos nuevos detrás de la flecha (`^`). CyberLauncher muestra un aviso la primera vez que se ejecuta con **Entendido**, **No mostrar más** y **Abrir Configuración de Windows**, y la misma acción está siempre disponible en **Ayuda → Fijar icono a la barra de tareas...** y en **Configuración → SISTEMA → Fijar icono en la bandeja del sistema de Windows**.

---

## Comportamiento relacionado

- **Instancia única**: un segundo lanzamiento enfoca la ventana existente en lugar de abrir otra copia.
- **Ocultar al perder el foco** y **Ocultar al hacer clic en el fondo** mandan el lanzador a la bandeja; los diálogos modales (Añadir / Editar, Configuración, aviso de anclaje) bloquean temporalmente el ocultado al perder el foco.
- El botón para ocultar envía el lanzador a la bandeja. **Alt+F4** sale de CyberLauncher.
- **Iniciar minimizado** abre los arranques por inicio de sesión directamente en la bandeja. Consulta [Activación](Activation-es), [Configuración](Settings-es) y [Atajos de teclado](Keyboard-Shortcuts-es).
