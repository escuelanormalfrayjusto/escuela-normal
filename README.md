# Escuela Normal Superior "Fray Justo Santa María de Oro"
### Sitio web institucional · Jáchal, San Juan, Argentina

Sitio web de la **Escuela Normal Superior "Fray Justo Santa María de Oro"** de San José de Jáchal. Presenta a la institución, sus cuatro niveles (Inicial, Primario, Secundario y Superior/ISFD), noticias, galerías de fotos y un formulario de consultas.

Es un sitio **estático**: no necesita servidor ni base de datos y se publica gratis con GitHub Pages.

> **Sitio publicado:** _completar con la dirección de GitHub Pages una vez publicado_ (ver [Publicar](#publicar-en-github-pages)).

---

## Qué incluye

| Página | Archivo |
|---|---|
| Inicio | `index.html` |
| Institución e historia | `institucion.html` |
| Propuesta educativa | `propuesta-educativa.html` |
| Nivel Inicial · Primario · Secundario | `nivel-inicial.html` · `nivel-primario.html` · `nivel-secundario.html` |
| Nivel Superior (profesorados, planes de estudio) | `nivel-superior.html` |
| Noticias (se cargan desde una planilla de Google) | `noticias.html` |
| Galería (4 álbumes con visor de fotos) | `galeria.html`, `galeria-eventos.html`, `galeria-promociones.html`, `galeria-muestras.html`, `galeria-comunidad.html` |
| Contacto y formulario de consultas | `contacto.html` |
| Confirmación de consulta enviada | `consulta-enviada.html` (no se indexa en Google) |

## Tecnologías

HTML5 · CSS3 · [Bootstrap](https://getbootstrap.com/) 5.3.0 · [Font Awesome Free](https://fontawesome.com/) 6.4.0 · JavaScript sin frameworks. Bootstrap y Font Awesome se cargan desde un CDN con **versión fija** (por eso hace falta internet para verlo completo). Tipografía del título: Great Vibes, incluida en el proyecto.

## Estructura del repositorio

```
├── index.html, institucion.html, propuesta-educativa.html, noticias.html, contacto.html ...
├── galeria*.html                Galería principal y un archivo por álbum
├── nivel-*.html                 Una página por nivel
├── consulta-enviada.html        Página de agradecimiento del formulario
├── robots.txt                   Indicaciones para buscadores
├── .nojekyll                    Evita que GitHub Pages procese el sitio con Jekyll
└── assets/
    ├── css/styles.css           Estilos propios (se cargan después de Bootstrap)
    ├── fonts/                   Fuente Great Vibes + su licencia
    └── img/                     Logos, íconos y fotos
        └── Galeria/             Fotos de los álbumes: Eventos, Promociones, Muestras, Estudiantes
```

## Verlo en tu computadora

- **Rápido:** abrí `index.html` con Chrome, Edge o Firefox.
- **Recomendado:** en una terminal dentro de esta carpeta, `python -m http.server 8000` y entrá a <http://localhost:8000>.

## Publicar en GitHub Pages

1. Creá un repositorio en GitHub y subí **el contenido** de esta carpeta (que `index.html` quede en la raíz, no dentro de otra carpeta).
2. En el repositorio: **Settings → Pages → Build and deployment → Source: Deploy from a branch**.
3. Elegí la rama `main` y la carpeta `/ (root)` y guardá.
4. A los pocos minutos queda en `https://USUARIO.github.io/NOMBRE-DEL-REPOSITORIO/`.

Todos los enlaces del sitio son relativos, así que funciona igual en esa dirección o en un dominio propio.

## Cómo actualizar el contenido

### Noticias (planilla de Google Sheets)
Las noticias **no se editan en el código**: se cargan desde una planilla de Google publicada como CSV (la dirección está en la constante `URL_CSV_GOOGLE_SHEETS` dentro de `noticias.html`). La primera fila de la planilla debe tener estos encabezados:

| Columna | Qué poner |
|---|---|
| `fecha` | `AAAA-MM-DD` (por ejemplo `2026-11-20`). Si todas las filas tienen fecha, se ordenan de la más nueva a la más vieja. |
| `categoria` | Etiqueta corta (por ejemplo `ACTOS`). |
| `titulo` | Título de la noticia. |
| `texto` (o `resumen`) | Cuerpo. Si es largo se muestra cortado con "Leer noticia completa". |
| `imagen` | Ruta o dirección de una imagen (opcional). |
| `autor` (o `publicado_por`) | Opcional; se muestra como "Publicado por". |

La noticia más reciente aparece grande y las demás al costado ("Ver más noticias" muestra el resto). Si la planilla está vacía, se ve "Aún no hay noticias publicadas".

### Fotos de las galerías
1. Guardá la foto en `assets/img/Galeria/<Álbum>/`. **Antes, achicala**: máximo 2560 px de lado mayor y menos de ~1,5 MB (si no, la página se vuelve lenta).
2. En el archivo del álbum (por ejemplo `galeria-eventos.html`), copiá un bloque `<div class="col"> ... </div>` existente y cambiá `src`, `data-img`, `alt` y `data-titulo`.
3. Las miniaturas se recortan solas a formato 4:3 sin deformar; al hacer clic se ve la foto completa con botones Anterior/Siguiente.

### Formulario de consultas
El formulario de `contacto.html` envía los datos a [Formspree](https://formspree.io/) (dirección en el atributo `action` del `<form>`); los mensajes llegan al correo configurado en la cuenta de Formspree. Recomendaciones:
- En el panel de Formspree, limitar los **dominios permitidos** a la dirección donde se publique el sitio.
- Revisar el límite mensual de envíos del plan que se use.
- Se pide nombre, correo, teléfono (opcional), motivo y mensaje: son datos personales, usarlos solo para responder la consulta.

### Menú y pie de página
Están **repetidos en cada página**. Si cambia un ítem del menú, un dato de contacto o el año, hay que editarlo en todos los `.html` (con "buscar y reemplazar" del editor, por ejemplo en VS Code: `Ctrl+Shift+H`).

## SEO (posicionamiento en Google)

**Ya implementado**
- Título y descripción únicos en cada página, con "Jáchal" y el nombre de la escuela.
- Un solo `<h1>` por página, jerarquía de títulos correcta y HTML válido según el validador del W3C.
- Datos estructurados (schema.org `School`) en la portada: nombre, dirección, correo y Facebook.
- Etiquetas Open Graph para que los enlaces se vean bien al compartirlos.
- `robots.txt` y metaetiqueta `robots`; la página `consulta-enviada.html` está marcada `noindex`.
- Todas las imágenes con texto `alt`, carga diferida (`lazy`) y fotos optimizadas (de ~46 MB a ~6 MB en las más pesadas); sin ubicación GPS incrustada en las fotos.
- Página rápida y adaptada a celulares (`viewport`, diseño responsive).

**Pendiente de hacer una vez publicado el sitio**
1. **Dirección canónica, sitemap y `og:image`:** necesitan la dirección final del sitio (`https://USUARIO.github.io/REPOSITORIO/`). Con esa dirección se agregan `rel="canonical"`, `og:url`, `og:image`, `sitemap.xml` y la línea `Sitemap:` de `robots.txt`.
2. **Google Search Console** (<https://search.google.com/search-console>): agregar el sitio, enviar el `sitemap.xml` y pedir la indexación de la portada.
3. **Perfil de Empresa de Google** (Google Maps): crear o reclamar la ficha de la escuela con la misma dirección y enlazar el sitio. Es lo que más ayuda a aparecer en búsquedas locales ("escuela normal Jáchal").
4. **Enlaces:** poner la dirección del sitio en la página de Facebook y en otros sitios oficiales.
5. **Contenido vivo:** publicar noticias con regularidad. Aviso: las noticias se cargan con JavaScript desde Google Sheets, por lo que Google puede indexarlas con menos facilidad que el texto fijo de las páginas.

> Ninguna mejora de SEO garantiza una posición determinada: Google tarda días o semanas en reflejar los cambios.

## Convenciones para no romper nada

- **GitHub Pages distingue mayúsculas de minúsculas.** `Foto.JPG` y `foto.jpg` son archivos distintos. Al enlazar una imagen, copiar el nombre **exacto** (incluida la carpeta `Galeria` con "G" mayúscula). Para archivos nuevos: minúsculas, sin tildes ni espacios, con guiones.
- Un solo `<h1>` por página y `alt` descriptivo en cada imagen.
- Colores definidos como variables al inicio de `styles.css`. El dorado `--dorado` es solo decorativo; para **texto dorado sobre fondo claro** usar `--dorado-texto` (si no, no se lee).
- No usar enlaces "latest" de Bootstrap/Font Awesome: mantener las versiones fijas.
- Antes de subir cambios grandes, validar el HTML en <https://validator.w3.org/>.

## Pendientes de contenido (los completa la institución)

- [ ] Niveles Inicial, Primario y Secundario: tienen el cartel "Sección en actualización" (salas, horarios, actividades).
- [ ] Hay **dos enlaces distintos de Google Maps** para la dirección (uno en `contacto.html` y otro en el resto de las páginas). Probarlos y dejar el correcto en todas.
- [ ] `nivel-superior.html` menciona las políticas "PEP, MEB, PTFD, PEGB, PEP y PEI": **"PEP" aparece dos veces**; revisar si es correcto.
- [ ] Revisar la frase "más de 100 años de historia" (portada) contra la historia de `institucion.html`.
- [ ] Teléfono institucional: hoy solo figuran dirección, correo y Facebook.
- [ ] Confirmar los derechos de uso de las fotos y, si aparecen personas (sobre todo menores), que exista autorización, **antes de hacer público el repositorio**.
- [ ] Archivos sin uso en las páginas: `assets/img/logo-con-texto.png` y `assets/img/fachada_escuela.jpg`; se pueden borrar si no se van a usar.

## Licencias de terceros

- Bootstrap 5.3.0 — MIT.
- Font Awesome Free 6.4.0 — íconos CC BY 4.0, fuentes SIL OFL, código MIT.
- Great Vibes — SIL Open Font License (incluida en `assets/fonts/`).
- Textos e imágenes: pertenecen a la institución. No se agregó una licencia abierta al repositorio; definirla es una decisión de la escuela.

## Contacto

Escuela Normal Superior "Fray Justo Santa María de Oro" · Calle Rivadavia Nº 858, entre calles Aberastain y General Paz · San José de Jáchal, San Juan · escuelanormalfrayjusto.jachal@gmail.com
