[English](FAQ) · **Español**

# Preguntas frecuentes

Preguntas generales sobre las funciones, la configuración y la resolución de problemas de CyberLauncher.

---

## General

### ¿Qué es CyberLauncher?
CyberLauncher es un lanzador de aplicaciones para Windows con esquinas activas, programador, monitor del sistema, interfaz de cristal y terminal integrada (Electron + React + TypeScript). Ofrece un flujo de trabajo rápido con teclado junto a Windows sin modificar archivos del sistema, con búsqueda difusa instantánea, indexación de archivos en todo el sistema y compatibilidad con apps UWP.

### ¿CyberLauncher es gratuito?
Sí. CyberLauncher es completamente gratuito y de código abierto bajo la licencia GPL-3.0-only. No hay funciones de pago, anuncios ni seguimiento. Puedes ayudar a que siga siendo gratuito [aquí](https://github.com/CyberGems/CyberLauncher#%EF%B8%8F-donate).

### ¿Sustituye CyberLauncher al menú Inicio de Windows?
No. CyberLauncher funciona junto al menú Inicio. Puedes usar ambos: pulsa `Alt+Shift+L` para CyberLauncher y `Win` para el menú Inicio.

### ¿Funciona CyberLauncher sin conexión?
Sí, salvo la comprobación de actualizaciones y las URL remotas de imágenes de fondo. La búsqueda, el lanzamiento, el programador y la monitorización son completamente locales.

---

## Búsqueda y lanzamiento

### ¿Cómo funciona la búsqueda difusa?
La búsqueda difusa encuentra resultados incluso si escribes de forma imperfecta. Por ejemplo, «chr» coincide con «Chrome», «Chroma», etc. Los resultados se ordenan por relevancia y frecuencia de uso (Más usados / Más recientes).

### ¿Puedo abrir apps UWP (Windows Store)?
Sí. CyberLauncher detecta las apps UWP / MSIX instaladas, extrae iconos limpios de los manifiestos y las abre mediante AUMID. Abre **Importar apps de Microsoft Store** desde el panel Añadir, el botón de paquete de la barra de título, `Más opciones (⋯)` o la Paleta de comandos, y elige las apps que quieras agregar. Consulta [Lanzamiento y búsqueda](Launch-and-Search-es).

### ¿Qué es Cyber Terminal?
Abre una sesión real de PowerShell o CMD dentro del panel con `Ctrl+J` (también el botón de terminal de la barra superior, `Más opciones (⋯) → Cyber Terminal` o la Paleta de comandos). Es una sesión PTY persistente: historial nativo del shell (`↑/↓`), cambio de shell (`Alt+1` / `Alt+2`) y soporte completo de programas interactivos. Por ejemplo, escribir `notepad` abre el Bloc de notas. Consulta [Lanzamiento y búsqueda](Launch-and-Search-es).

### ¿Puedo ejecutar apps como administrador?
Sí, solo para ejecutables (`.exe`, `.bat`, `.cmd`, `.ps1`, `.msi`, `.lnk`). Pasa el cursor sobre un resultado ejecutable de la búsqueda del sistema y pulsa el botón de escudo que aparece, o activa el interruptor de administrador por app en el panel Añadir / Editar. Un aviso de UAC confirma la elevación.

### ¿Cómo añado archivos o carpetas personalizados?
Arrastra y suelta archivos, accesos directos o carpetas del Explorador sobre el lanzador (`SUELTA PARA AÑADIR APP`). Un archivo crea un acceso que lo abre; una carpeta crea un acceso que la abre en el Explorador. También puedes autorizar carpetas para la búsqueda en `Configuración → MOTOR DE BÚSQUEDA → DIRECTORIOS AUTORIZADOS PARA INDEXAR`. Consulta [Organización](Organization-es).

---

## Indexador

### ¿Qué es el indexador de archivos?
El motor de indexación híbrido recorre tus directorios para construir una base de datos de archivos consultable. Admite profundidad configurable, unidades del sistema y carpetas autorizadas personalizadas. Pulsa `Tab` en el cuadro de búsqueda para ver resultados de todo el sistema con filtros `MIXTO / PROGRAMAS / CARPETAS / ARCHIVOS`.

### ¿La indexación ralentiza el ordenador?
La indexación se ejecuta en segundo plano con un impacto mínimo. Puedes omitir la indexación de la unidad completa, reducir el `NIVEL DE PROFUNDIDAD` o desactivar el `SERVICIO DE BÚSQUEDA INDEXADA` para mejorar el rendimiento.

### ¿Cómo añado carpetas al índice?
Ve a `Configuración → MOTOR DE BÚSQUEDA → DIRECTORIOS AUTORIZADOS PARA INDEXAR → AÑADIR DIRECTORIO`.

### ¿Puedo indexar carpetas ocultas?
Sí, con dos interruptores independientes: `INCLUIR CARPETAS OCULTAS (DOTFILES)` (las muestra en los resultados) e `INDEXAR DENTRO DE CARPETAS OCULTAS` (recorre su contenido recursivamente, con mayor consumo de recursos).

---

## Activación

### ¿Qué son las esquinas activas?
Las esquinas activas invocan el lanzador al llevar el cursor a una esquina activada de la pantalla (solo el monitor activo, con retardo anti-accidentes). Configúralas en `Configuración → GENERAL → ACTIVACIÓN POR ESQUINAS DE PANTALLA`. Consulta [Activación](Activation-es).

### ¿Puedo cambiar el atajo global?
Sí. Ve a `Configuración → GENERAL → ATAJO DE ACTIVACIÓN`, haz clic en el campo y pulsa tu combinación. Los atajos por app se asignan en el panel Añadir / Editar de cada acceso. Consulta [Atajos de teclado](Keyboard-Shortcuts-es).

### ¿Cómo funciona con varios monitores?
Ancla un monitor o elige `Seguir cursor` (`Configuración → GENERAL → MONITOR DE PANTALLA`) para abrirlo donde lo invoques (atajo, esquina o bandeja).

---

## Personalización

### ¿Puedo usar mi propia imagen de fondo?
Sí. `Configuración → APARIENCIA → TIPO DE FONDO → Imagen`, y después elige una predefinida, **Examina** tu PC o pega una **URL DE FONDO PERSONALIZADO**. La 4.ª casilla guarda tu imagen de forma persistente. Consulta [Personalización](Customization-es).

### ¿Cómo cambio la escala de las tarjetas?
Un deslizador: `Configuración → APARIENCIA → ESCALA DE CUADRÍCULA DE TARJETAS` ajusta la densidad de tarjetas del 50% al 150%. No hay un zoom separado de toda la interfaz ni presets fijos `0.8×–1.4×`.

### ¿Qué idiomas de interfaz puedo elegir?
Elige inglés, español, alemán, francés, italiano o portugués (Brasil) en `Configuración → GENERAL → IDIOMA DE LA INTERFAZ`. El cambio se aplica al instante. Consulta [Idiomas y localización](Languages-and-Localization-es) para conocer el respaldo y la revisión pendiente.

---

## Monitorización del sistema

### ¿Qué estadísticas del sistema se muestran?
La **barra superior** muestra RAM y CPU en vivo (haz clic en cualquiera para abrir el HUD `RECURSOS DEL SISTEMA`: memoria usada/total, núcleos, tiempo de actividad y contador de aperturas). El HUD `ALMACENAMIENTO` muestra el espacio libre/total por unidad. El pie refleja el tiempo de actividad, las aperturas de las últimas 24 h y la fecha y hora. Consulta [Sistema y monitorización](System-and-Monitoring-es).

### ¿Qué es el Programador?
Ábrelo desde el reloj de la barra superior, la fecha y hora del pie o `⋯ → Programador de tareas`: encola un acceso o un comando de consola con cuenta atrás en minutos y segundos (`PROGRAMAR EJECUCIÓN`), sigue las cuentas atrás en vivo y cancela cuando quieras. Consulta [Sistema y monitorización](System-and-Monitoring-es).

---

## Resolución de problemas

### Windows muestra un aviso de SmartScreen al instalar
Es normal en las versiones nuevas hasta que Windows les dé reputación suficiente; consulta [Instalación y configuración](Installation-and-Setup-es#windows-smartscreen): haz clic en **Más información** y después en **Ejecutar de todos modos**.

### El lanzador no aparece
- Comprueba si CyberLauncher está en ejecución (bandeja del sistema; Windows puede ocultarlo tras el desbordamiento `^`, consulta la ayuda de anclaje en [Activación](Activation-es))
- Prueba de nuevo el atajo global
- Comprueba si el atajo entra en conflicto con otra app (`Configuración → GENERAL`)

### El atajo global no funciona
- Algunas apps capturan las teclas antes; prueba otra combinación
- Los atajos registrados por una app sin elevar no se disparan cuando una ventana elevada (administrador) tiene el foco; ejecutar CyberLauncher como administrador ayuda en ese caso
- Vuelve a registrarlo en `Configuración → GENERAL → ATAJO DE ACTIVACIÓN`

### Las apps no aparecen en la búsqueda
- Comprueba que `Configuración → MOTOR DE BÚSQUEDA → SERVICIO DE BÚSQUEDA INDEXADA` está activado (`SYSTEM ONLINE`)
- Verifica que `DIRECTORIOS AUTORIZADOS PARA INDEXAR` cubre tus carpetas
- Apaga y enciende el servicio y ajusta el `NIVEL DE PROFUNDIDAD`
- Para apps de la Store usa `Más opciones (⋯) → Importar apps de Microsoft Store`

### Faltan apps UWP
- Abre `Más opciones (⋯) → Importar apps de Microsoft Store` y espera a la lista de apps instaladas
- Pulsa **Importar**; usa el cuadro `Buscar apps instaladas` para encontrarlas

### Alto consumo de memoria
- Reduce el `NIVEL DE PROFUNDIDAD` y omite la indexación de la unidad completa
- Baja el `NIVEL DE DESENFOQUE DE FONDO` y prefiere fondos Sólidos
- `Configuración → RESPALDO Y DATOS → MANTENIMIENTO DE ICONOS → Actualizar todos los iconos` limpia los archivos huérfanos de la caché de iconos

---

## Colaborar

### ¿Cómo informo de un error?
Abre una incidencia en [GitHub Issues](https://github.com/CyberGems/CyberLauncher/issues) con:
- Versión de CyberLauncher (la muestra `Acerca de`) + salida de `Acerca de → Copiar diagnóstico`
- Versión de Windows
- Pasos para reproducirlo
- Comportamiento esperado frente al obtenido

### ¿Cómo aporto código?
1. Haz un fork del repositorio
2. Crea una rama para tu función
3. Asegúrate de que `npm run lint` (`tsc --noEmit`) pasa
4. Envía una solicitud de cambios con una descripción clara

### ¿Cómo ayudo con las traducciones?
Las traducciones están en `shared/i18n/locales/*.json`, con el inglés como referencia y `src/locales.ts` como fachada del renderer. Los metadatos viven en `shared/i18n/languages.json`. Actualiza todos los catálogos, conserva los marcadores y ejecuta `npm run i18n:check`, `npm run installer:check` y `npm run test:i18n` antes de enviar una PR. Se agradece especialmente la revisión nativa de alemán, francés, italiano y portugués (Brasil).

### ¿Cómo puedo donar?
Consulta la [sección Donar](https://github.com/CyberGems/CyberLauncher#%EF%B8%8F-donate) del README principal.
