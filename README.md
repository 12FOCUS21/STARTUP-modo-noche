# Modo Noche

**[Ver la página en GitHub Pages](https://12focus21.github.io/STARTUP-modo-noche/)**

Modo Noche es un proyecto de Programación Aplicada II. Presenta una startup ficticia de accesorios para el descanso, como lentes rojos, antifaces y lámparas de luz tenue. El sitio tiene tres páginas: **Inicio**, **Catálogo** y **Contacto**.

La estructura está hecha con HTML5 y el diseño con Bootstrap 5.3.9 local, sin CSS propio. El formulario usa JavaScript para mostrar una simulación del correo en una ventana modal. No envía correos, no guarda datos y no realiza ventas.

Para probar el proyecto sin conexión, descarga el repositorio y abre `index.html` en el navegador, sin moverlo de su carpeta.

## Guía para la exposición

| Bloque | Cómo se usa y para qué sirve |
| --- | --- |
| `head` | Declara UTF-8, configura el ancho de pantalla con `viewport` y carga la hoja local de Bootstrap. No hay CSS propio. |
| `header`, `nav`, `navbar` y `collapse` | Agrupan el menú común. Bootstrap lo pliega en móvil; los enlaces son relativos y `aria-current` indica la página actual. |
| `main`, `section` y encabezados | Separan el contenido principal de la navegación. Cada página tiene un título principal y subdivisiones con `h2` y `h3`. |
| `container`, `row`, `col-md-6` y `col-lg-4` | Alinean el contenido y distribuyen las tarjetas en una, dos o tres columnas según el ancho. `g-4` deja separación. |
| `article`, `card`, `badge` y `img` | Cada producto tiene foto, texto alternativo, categoría, precio y enlace. `ratio-4x3` iguala el marco; `object-fit-cover` o `object-fit-contain` ajusta la foto. |
| `alert` y `strong` | Destacan el producto de lanzamiento y el aviso de que el registro es una simulación. |
| `accordion` | Agrupa las preguntas frecuentes. Se abre con los atributos `data-bs-*`, sin código JavaScript propio. |
| `table-responsive`, `thead`, `tbody` y `th` | Presentan accesorios por categoría. `scope` identifica encabezados de columna o fila. |
| `form`, `label`, `input`, `select` y `textarea` | Recogen los datos de ejemplo. `for` vincula las etiquetas y `required` activa la validación del navegador. |
| `modal` y `contacto.js` | Muestran la vista previa del correo al validar el formulario. No se guardan datos ni se envían correos. |
| `footer` | Cierra las tres páginas y mantiene centrada la identificación del proyecto. |

Las imágenes y los precios son referenciales. Para preparar el informe de Word, captura la página de Inicio completa y usa esta tabla como guía para explicar cada bloque con un fragmento del código.

## Fuentes de las imágenes

- [Antifaz](https://commons.wikimedia.org/wiki/File:Schlafmaske.jpg): Xocolatl, dominio público.
- [Tapones](https://commons.wikimedia.org/wiki/File:Earplugs_-_single_use_and_reuse.jpg): Bill Ebbesen, [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/).
- [Lámpara](https://www.pexels.com/photo/lamp-on-a-nightstand-17994856/): Osmany Mederos; [cortinas](https://www.pexels.com/photo/modern-bedroom-interior-with-bed-near-window-with-curtains-6444972/): [licencia de Pexels](https://www.pexels.com/license/).
- [Lentes rojos](https://commons.wikimedia.org/wiki/File:Red_Teashades_(20241118101747).jpg): 茅野ふたば, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), imagen redimensionada.
- [Máquina de ruido blanco](https://commons.wikimedia.org/wiki/File:White_noise_machine.jpg): Karnuiloa, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Foto referencial de un equipo Marpac, sin afiliación con Modo Noche.
