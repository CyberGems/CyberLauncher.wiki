[English](Languages-and-Localization) · **Español**

# Idiomas y localización en CyberLauncher

CyberLauncher incluye inglés, español, alemán, francés, italiano y portugués (Brasil). El inglés es el idioma de referencia y de respaldo.

## Cambiar el idioma de la interfaz

1. Abre **Configuración → General** en CyberLauncher.
2. En **Idioma de la interfaz**, elige el idioma que quieras. El cambio se aplica al instante, sin reiniciar.
3. La elección se guarda y se incluye en los respaldos. Restaurar un respaldo recupera su idioma válido.

Un idioma válido del disco o del respaldo tiene prioridad sobre la elección en caché. Sin ninguno de ellos, la app utiliza el idioma del sistema si está disponible; en caso contrario, utiliza el inglés. Las variantes regionales se resuelven al idioma admitido. El portugués utiliza el formato de Brasil.

## Qué cubren las traducciones

- Configuración inicial, menús, botones, ajustes, tooltips, nombres accesibles y mensajes de estado.
- Bandeja, diálogos nativos, alertas, CyberBot y ventanas auxiliares, con actualización del idioma mediante los datos compartidos.
- Los siete comandos del menú contextual propio de los campos editables y la ayuda de la terminal.
- El instalador ofrece los mismos seis idiomas y muestra el selector también al reinstalar. Su elección es independiente del idioma guardado en la app.

Cambiar de idioma conserva los nombres personalizados de apps y categorías, sus identificadores y sus relaciones. Los respaldos antiguos en inglés y español siguen siendo compatibles. Los nombres de archivo, rutas y contenido del usuario no se traducen.

## Respaldo y límites de verificación

- El inglés se utiliza como respaldo. Los controles de CI rechazan claves ausentes, textos vacíos y marcadores incompatibles en los seis catálogos.
- Las fechas, los números y las reglas de plural usan el idioma seleccionado. Las notas de versión históricas conservan sus secciones en inglés y español; si no hay sección traducida, se muestra la fuente en inglés.
- Los textos en alemán, francés, italiano y portugués (Brasil) no cuentan todavía con revisión de hablantes nativos.
- Pasan las pruebas automáticas de idioma, restauración, menús y datos de ventanas, además de compilación y comprobaciones del paquete. En Windows se observaron los seis idiomas del instalador, su bienvenida en portugués de Brasil y las seis opciones de Configuración.
- Sigue pendiente la revisión visual completa en los seis idiomas: cambios en vivo, todas las pantallas, bandeja y diálogos, menús de edición, accesibilidad, ventanas estrechas y variantes de apariencia. Tampoco se comprobó una instalación real ni el arranque de una distribución instalada o portable.
- Las capturas del README y la wiki se mantienen en inglés y español. No acreditan una revisión visual de todos los idiomas. La [auditoría integrada](https://github.com/CyberGems/CyberLauncher/blob/main/docs/i18n-migration-plan.md#stage-6-integrated-audit-and-handoff) registra las pruebas y los pendientes.

## Ayuda a traducir

Las correcciones van al catálogo de idioma del repositorio de la app, no a esta wiki. Esta página explica la función; el catálogo alimenta la app y se verifica en CI.

- Edita un catálogo: `shared/i18n/locales/<language>.json`. Aquí el portugués de Brasil usa `pt.json`.
- Cambia solo el valor traducido. No toques claves ni marcadores de posición.
- Deja tal cual los nombres de producto, las teclas de atajo y los identificadores de código.
- Ejecuta `npm run i18n:check` antes de abrir el pull request.
- Para revisarlas en paralelo, ejecuta `curl -O https://raw.githubusercontent.com/CyberGems/.github/main/scripts/phrasebook.py` y `python phrasebook.py --locale de`, y abre el HTML generado.
- Envía un pull request por idioma y explica qué cadena cambió y por qué.

Si el texto que quieres corregir no está en un catálogo, por ejemplo el texto del instalador, abre un issue en el repositorio de la app.

Añadir un idioma nuevo requiere algo más que un catálogo: el registro de idiomas, todos los catálogos, el instalador y las guardias de localización. Abre un issue primero para planificarlo.

Más información: [¿Cómo se usa CyberLauncher?](How-Do-You-Use-es)
