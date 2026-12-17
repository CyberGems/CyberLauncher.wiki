[English](Customization) · **Español**

# Personalización

CyberLauncher ofrece opciones de superficie, fondo, cristal, escala, idioma y animación (`Configuración → APARIENCIA`, `GENERAL`, `SISTEMA`).

![Ajustes de Apariencia de CyberLauncher mostrando las imágenes de fondo predeterminadas, el campo de URL de imagen personalizada y los controles de cristal y opacidad](images/settings-presets-es.png)

*Selector de fondos predefinidos en los ajustes de Apariencia, con la URL de imagen personalizada y los controles de cristal y opacidad debajo.*

---

## Fondos (`Configuración → APARIENCIA`)

### Tipos de fondo (`TIPO DE FONDO`)
| Tipo | Descripción |
|---|---|
| **Imagen** | Foto predefinida incluida o una subida propia |
| **Degradado** | Fondo de degradado de color |

`Personaliza el tema visual de fondo del lanzador.`

### Superficie de interfaz (`TEMA DE SUPERFICIE`)
Tres superficies cambian paneles y texto sin tocar tu fondo ni tu acento:

| Superficie | Efecto |
|---|---|
| **Predeterminado** | El tema oscuro original |
| **Gris** | Paneles grises sobrios; el acento se neutraliza salvo en la marca |
| **Claro** | Paneles pálidos y texto oscuro; los degradados y las imágenes predefinidos ganan variantes pálidas |

Los cambios se aplican al instante al lanzador y a los menús de bandeja. CyberBot conserva su diseño propio en todas las superficies.

Los tintes de acento se eligen por separado y recolorean la interfaz en todas las superficies; el logotipo de CyberLauncher conserva su identidad cian.

### Imágenes predefinidas (`IMÁGENES DE FONDO PREDEFINIDAS`)
`Elige una predefinida, súbela desde tu PC o pega la URL de una imagen.`
- Las predefinidas vienen con la app (nombres relativos, funcionan tras instalar en cualquier PC)
- Aplicación con un clic y vista previa en vivo
- Los fondos antiguos con ruta absoluta migran automáticamente a las predefinidas actuales

### Ranura personalizada (4.ª miniatura)
La última casilla de la cuadrícula es tu imagen personalizada persistente:
- **Examina** tu PC o pega una **URL DE FONDO PERSONALIZADO** (`https://example.com/background.jpg`) + **Aplicar**
- Miniatura en vivo (los archivos locales se resuelven desde disco, las URL `http`/`data:` se muestran directamente)
- La **X** permanente de la esquina la borra (`Quitar imagen personalizada`); al pasar el ratón aparece el botón de examinar

### Vista sin desenfoque
Mientras arrastras los deslizadores de fondo o cambias imágenes y colores, el desenfoque se oculta temporalmente (patrón de CyberFeeds) para que juzgues la imagen original, y se restaura al soltar.

---

## Cristal y legibilidad (`Configuración → APARIENCIA`)

| Opción | Descripción |
|---|---|
| **NIVEL DE DESENFOQUE DE FONDO** | `Ajusta la intensidad del desenfoque del fondo para mejorar la legibilidad` (dirección del deslizador corregida en v1.9.x, vista previa en vivo, 0 % = nitidez total) |
| **OPACIDAD DEL FONDO** | `Controla la transparencia del fondo de la ventana del lanzador` |
| **Intensidad de cristal** | Fuerza del efecto de vidrio esmerilado de los paneles (fondos translúcidos + brillos de acento neón); también controla el oscurecimiento de la imagen |

> No hay un deslizador de «capa oscura» independiente; el tinte de acento se elige en Apariencia.

---

## Escala de tarjetas

| Opción | Ubicación | Efecto |
|---|---|---|
| **ESCALA DE CUADRÍCULA DE TARJETAS** | `Configuración → APARIENCIA` | `Ajusta la escala de la cuadrícula para ver más o menos accesos sin desplazarte` (densidad de tarjetas, 50% a 150%) |

> No hay un deslizador de zoom de toda la interfaz ni presets `0.8× / 1.0× / 1.2× / 1.4×`. El único control
> de escala es el deslizador de la cuadrícula de tarjetas.

---

## Idioma

### Interfaz en seis idiomas
CyberLauncher incluye inglés, español, alemán, francés, italiano y portugués (Brasil), con cambio instantáneo e idioma guardado en ajustes y respaldos. Consulta [Idiomas y localización](Languages-and-Localization-es) para conocer el idioma de respaldo y la revisión visual y lingüística pendiente.

### Cambiar de idioma
1. Ve a `Configuración → GENERAL → IDIOMA DE LA INTERFAZ`
2. `Selecciona el idioma de visualización de los menús y paneles de CyberLauncher`
3. Elige cualquiera de los seis idiomas; el cambio se aplica al instante

### Alcance de la traducción
Están traducidos los menús, botones, etiquetas de ajustes, tooltips, pistas (`'>' Terminal  •  [Tab] Sistema`), notificaciones, confirmaciones, HUD, ayuda de la terminal y diálogos de actualización.

---

## Consejos de rendimiento
En equipos modestos:
- Baja el **NIVEL DE DESENFOQUE DE FONDO** (el desenfoque es el efecto más costoso)
- Prefiere fondos **Degradados** antes que imágenes grandes
