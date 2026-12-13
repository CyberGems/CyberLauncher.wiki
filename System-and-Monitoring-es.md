[English](System-and-Monitoring) · **Español**

# Sistema y monitorización

CyberLauncher incluye monitorización del sistema en tiempo real, información de almacenamiento, un programador de ejecuciones y un historial de ejecuciones, todo como HUD superpuestos.

Los tres HUD también se abren desde `Más opciones (⋯)`: `Diagnóstico del sistema (HUD)`, `Diagnóstico de almacenamiento`, `Programador de tareas`.

![Panel HUD de Recursos del sistema en CyberLauncher mostrando uso de RAM, procesador y núcleos, tiempo activo e información rápida](images/system-es.png)

*Panel HUD de Recursos del sistema mostrando uso de memoria en vivo, procesador, tiempo activo e información rápida.*

![Panel HUD de Almacenamiento en CyberLauncher mostrando las unidades C a H con barras de uso en cian y ámbar, espacio libre y capacidad total](images/storage-es.png)

*Panel HUD de Almacenamiento mostrando el porcentaje de uso de cada unidad, los avisos de uso alto, el espacio libre y la capacidad total en un solo cajón lateral.*

---

## Monitor del sistema

### Barra superior
La barra superior muestra indicadores en vivo:
| Elemento | Descripción |
|---|---|
| **RAM** | Uso de memoria (usada / total GB); un clic abre el HUD |
| **CPU** | Utilización del procesador + número de núcleos; un clic abre el HUD |
| **Reloj** | Reloj digital opcional (`Configuración → SISTEMA → Mostrar reloj digital en la barra superior`); se oculta solo en pantallas estrechas |

### HUD de recursos del sistema (`RECURSOS DEL SISTEMA`)
| Sección | Contenido |
|---|---|
| **RENDIMIENTO** | `Memoria (RAM)` con `Usada: X GB` / `Total: Y GB`, `Procesador` con `{n} núcleos`, `Tiempo de actividad` |
| **INFO** | `Aperturas de hoy` (contador de aperturas), `Atajo de activación` (atajo actual), `Plataforma` (Windows) |

Las barras de progreso cambian de color según la carga. El contador de aperturas cubre las **últimas 24 horas** (`Aperturas en las últimas 24 horas`) y se refleja en el pie.

---

## HUD de almacenamiento (`ALMACENAMIENTO`)

### Información de unidades (`UNIDADES`)
Lista las unidades del sistema detectadas:
- `Unidad {letra}` con `Libre: X GB` / `Total: Y GB`
- Porcentaje de uso con barra de progreso
- Estado `Analizando unidades...` mientras se enumeran

### Configuración (`CONFIGURACIÓN`)
- `Carpeta de datos`: ruta a `%APPDATA%/CyberLauncher` (configuración + caché de iconos)
- Botón `Abrir carpeta` para mostrarla en el Explorador

---

## Programador de ejecuciones (`PROGRAMADOR`)

Se abre desde el reloj de la barra superior, la fecha y hora del pie (`Hora y fecha del sistema — Clic para el Programador de tareas`) o `⋯ → Programador de tareas`.

### Programar una tarea (`NUEVA TAREA PROGRAMADA`)
`Ejecuta un acceso o comando tras una cuenta atrás.`
1. Elige el tipo: **ACCESO** (`SELECCIONAR ACCESO` con buscador inline entre tus accesos y categorías) o **CONSOLA CMD** (texto libre)
2. Pon el **TIEMPO DE ESPERA** en Minutos + Segundos
3. Pulsa **PROGRAMAR EJECUCIÓN** (`Lanzar X` / `Consola: "cmd..."` en cola)

La vista lateral **TAREAS** muestra un reloj analógico en cristal oscuro con la marca de agua del icono de CyberLauncher y lectura digital integrada junto a las cuentas atrás activas.

### Tareas activas (`TAREAS PROGRAMADAS ACTIVAS`)
| Elemento | Descripción |
|---|---|
| **Contador** | `{n} ACTIVAS` ejecuciones pendientes |
| **Fila** | `Ejecutable local` o `Comando: ...` + **Cuenta atrás** en vivo |
| **Cancelar** | `Cancelar ejecución` por tarea |
| **Estado** | Alternancia `Mostrar / Ocultar tareas`; `No hay ejecuciones pendientes en cola` cuando está vacía |

Notas:
- Se pueden encolar varias tareas; mientras hay alguna pendiente, el proceso de interfaz permanece despierto en la bandeja
- Las tareas programadas se guardan en la configuración y se incluyen en la exportación / importación de `Configuración → RESPALDO Y DATOS` y en las copias automáticas; las cuentas atrás se pausan al cerrar CyberLauncher y se reanudan en la siguiente apertura

### Casos de uso
- Abrir apps de trabajo tras un retardo
- Ejecutar comandos de consola con temporizador
- Abrir apps de reuniones antes de una llamada
- Ejecuciones retardadas de comandos del shell o scripts mediante Cyber Terminal

---

## Historial de ejecuciones (`HISTORIAL DE EJECUCIONES`)

El HUD `Abrir historial de ejecuciones` registra todo lo que abres (guardado en `cyber_launch_history`):

Cada registro muestra icono, nombre, **RUTA**, **TIEMPO** relativo (`Ahora mismo`, `hace {m}m`, `hace {h}h`, `hace {d}d`) y tipo (`Aplicación`, `App de la Windows Store`, `Archivo`, `Carpeta`).

| Acción | Descripción |
|---|---|
| **Volver a abrir** | Haz clic en un registro para abrir el elemento de nuevo |
| **Quitar** | `Quitar registro de ejecución del historial` por elemento |
| **BORRAR MEMORIA** | Borra todo el historial |

> No hay ajustes de máximo de elementos ni de período de conservación, ni filtro de texto dentro del historial. Las vistas seleccionadas están en el panel principal: **MÁS USADOS** (por recuento total, `Reiniciar más usados`) y **MÁS RECIENTES** (por última apertura, `Quitar de recientes` / `Reiniciar más recientes`); consulta [Organización](Organization-es).

---

## Centro de energía del sistema

Situado en el pie, el Centro de energía da acceso directo a los comandos básicos de energía:
- **Apagar**: apagado limpio mediante comandos del sistema
- **Reiniciar**: reinicio seguro del equipo
- **Suspender**: pone el sistema en espera de bajo consumo
- **Cerrar sesión**: cierra la sesión actual de Windows
- **Bloquear**: bloquea al instante la sesión de Windows

Cada acción abre un modal de programación (cerrable con su X de la esquina) para **aplicarla de inmediato o tras un retardo**:

- Presets de `5 / 10 / 15 / 30 minutos` y un campo de minutos personalizados.
- El cierre forzado opcional de apps en apagado, reinicio y cierre de sesión.

Las acciones programadas muestran un chip flotante de cuenta atrás con botones **Aplicar ahora** y **Cancelar**.

- La cuenta atrás se guarda en la configuración, así que se pausa al cerrar CyberLauncher y se reanuda en la siguiente apertura; las programaciones vencidas se cancelan, nunca se disparan al arrancar.
- Al ocultar la ventana en la bandeja con una programación pendiente, Windows muestra un aviso recordando que la cuenta atrás sigue corriendo.

---

## Copias de seguridad automáticas

El motor de copias, la exportación y la restauración están documentados en [Copias de seguridad](Backup-es).

## Avisos de escritorio independientes

Las tareas programadas y las cuentas atrás inminentes cuentan con avisos superpuestos dedicados:
- Se dibujan en una ventana de escritorio independiente y ligera
- Los avisos siguen visibles y te alertan aunque el panel principal esté oculto o minimizado en la bandeja
- Cuenta atrás visual con seguimiento del progreso y opción directa de cancelación

---

## Reloj, tiempo de actividad y contador de aperturas

| Ubicación | Control |
|---|---|
| **Reloj de cabecera** | `Configuración → SISTEMA → Mostrar reloj digital en la barra superior` (`Muestra la hora digital en la cabecera junto a los monitores de CPU y RAM`) |
| **Tiempo de actividad en el pie** | `Mostrar tiempo de actividad en el pie` (`Tiempo de actividad del sistema`, tooltip `Tiempo de actividad del sistema`) |
| **Aperturas en el pie** | `Mostrar contador de aperturas en el pie` (`Aperturas en las últimas 24 horas`) |
| **Fecha y hora en el pie** | `Mostrar fecha y hora en el pie` (`Fecha actual`); un clic abre el Programador de tareas |

Cada segmento del pie también se puede ocultar con clic derecho (`Ocultar tiempo de actividad` / `Ocultar contador de aperturas` / `Ocultar fecha y hora`, además de `Ajustes del pie...`).

### Diagnóstico
`Acerca de → Copiar diagnóstico` (`Diagnóstico copiado`) copia información del entorno y la versión para los informes de errores. El HUD del sistema (`Ctrl+H`) muestra el uso de CPU, RAM y disco en línea, y el pie puede mostrar el tiempo de actividad del sistema.
