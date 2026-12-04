# Prácticas de HTML5: currículum y página institucional

Este repositorio contiene dos ejemplos de páginas construidas con HTML5. El objetivo es reconocer cómo se organiza el contenido con etiquetas semánticas y cómo se usan elementos de texto, imágenes, enlaces y listas.

## Ejemplos

- [`cv.html`](./cv.html): currículum vitae con secciones de perfil, formación, experiencia, docencia, proyectos, publicaciones y contacto. Incluye un menú de navegación que enlaza con las secciones de la misma página.
- [`index.html`](./index.html): página institucional de la Universidad Técnica Estatal de Quevedo, con información de la facultad y la carrera, una imagen y listas de contenidos y tecnologías.

## Estructura básica de un documento HTML5

Los dos archivos siguen la estructura general de un documento HTML:

```html
<!doctype html>
<html lang="es">
  <head>
    <meta charset="UTF-8">
    <title>Título de la página</title>
  </head>
  <body>
    <!-- Contenido visible de la página -->
  </body>
</html>
```

- `<!doctype html>` indica al navegador que el documento utiliza HTML5.
- `<html>` contiene todo el documento. El atributo `lang="es"` identifica el idioma principal.
- `<head>` contiene metadatos que describen el documento y no forman parte del contenido visible.
- `<meta charset="UTF-8">` permite interpretar correctamente caracteres como tildes y eñes.
- `<title>` define el título que aparece en la pestaña del navegador.
- `<body>` contiene el contenido que ve la persona que visita la página.

## Etiquetas utilizadas

### Organización semántica

Las etiquetas semánticas describen el propósito de cada zona del contenido. Ayudan a que el documento sea más claro y fácil de recorrer.

- `<header>` presenta el encabezado de la página o de una sección. En el CV contiene el nombre, el cargo y el menú; en la página institucional contiene el nombre de la universidad.
- `<nav>` agrupa enlaces de navegación. En el CV permite saltar directamente a cada apartado.
- `<main>` contiene el contenido principal de la página. Debe representar el tema central del documento.
- `<section>` agrupa contenido relacionado bajo un tema. En el CV, cada sección presenta un área distinta, como formación o experiencia.
- `<footer>` reúne información al final de la página. En estos ejemplos contiene información institucional y un enlace para volver al inicio.

### Texto y jerarquía

- `<h1>` a `<h6>` representan títulos de distintos niveles. Se deben elegir según la jerarquía del contenido, no solo por el tamaño visual. Por ejemplo, el nombre de la institución o el título principal puede ser `<h1>`, y los apartados pueden usar `<h2>`.
- `<p>` representa un párrafo de texto.

### Enlaces e imágenes

- `<a href="...">` crea un enlace. En el CV, los enlaces con direcciones como `#perfil` llevan a un apartado de la misma página; `mailto:` abre una aplicación de correo.
- `<img src="..." alt="...">` inserta una imagen. `src` indica la ruta del archivo y `alt` proporciona una descripción textual útil para accesibilidad o cuando la imagen no carga. Las imágenes informativas deben tener un texto alternativo descriptivo.

### Listas

- `<ul>` crea una lista sin orden, apropiada cuando el orden de los elementos no importa; por ejemplo, las tecnologías de la página institucional.
- `<ol>` crea una lista ordenada, apropiada cuando la secuencia o numeración importa; por ejemplo, los contenidos enumerados o la formación académica.
- `<li>` representa cada elemento de una lista `<ul>` o `<ol>`.
- `<dl>` presenta una lista de términos y sus descripciones; `<dt>` identifica el término y `<dd>` contiene su descripción. La página institucional usa este patrón para explicar las partes de un documento HTML.

## Cómo se aplican en los ejemplos

### Currículum vitae

El CV usa etiquetas semánticas para separar las partes de la página: `<header>` presenta la información de la persona, `<nav>` ofrece accesos a los apartados, `<main>` contiene el currículum, cada `<section>` agrupa un tema y `<footer>` cierra el documento. Las listas `<ol>` y `<ul>` organizan estudios, experiencia y actividades. Los enlaces internos permiten navegar entre secciones sin salir de la página.

Para crear un nuevo apartado, se puede asignar un identificador y enlazarlo desde el menú:

```html
<nav>
  <a href="#formacion">Formación académica</a>
</nav>

<section id="formacion">
  <h2>Formación académica</h2>
  <p>Información sobre estudios y títulos.</p>
</section>
```

### Página institucional

La página institucional usa `<header>` para identificar a la universidad, `<main>` para agrupar la información principal y `<footer>` para presentar el cierre institucional. Dentro del contenido combina encabezados para mostrar la jerarquía entre universidad, facultad y carrera; `<img>` para el logotipo; y listas `<ol>`, `<ul>` y `<dl>` para organizar distintos tipos de información.

## Recomendaciones

- Mantener una jerarquía coherente de encabezados: normalmente un `<h1>` principal y encabezados de nivel inferior para sus apartados.
- Usar etiquetas por su significado y no solo por su apariencia; la presentación visual se controla principalmente con CSS.
- Incluir `alt` descriptivo en imágenes informativas y `alt=""` en imágenes puramente decorativas.
- Usar identificadores únicos (`id`) para los destinos de los enlaces internos.
- Mantener el contenido principal dentro de `<main>` y reservar `<nav>` para los bloques de navegación.
