# 🕯️ Proyecto Integrador: Colección Cofrade

> Detrás de cada artículo cofrade hay una historia, una devoción y un recuerdo de la Semana Santa.

## 📌 Datos del proyecto

- **Autor:** Martín Alexey Motilla Ayuso
- **Usuario de GitHub:** `martinmotilla`
- **Curso:** 1.º DAM
- **Ciclo formativo:** Desarrollo de Aplicaciones Multiplataforma
- **Asignatura:** Lenguaje de Marcas y Sistemas de Gestión de Información
- **Centro:** MEDAC
- **Curso académico:** 2026/2027
- **Tecnologías principales:** HTML5, CSS3 y XML
- **Objetivo:** conseguir un Guinness World Record en 2028.

### Conceptos principales

- **Colección:** conjunto de artículos cofrades reunidos a lo largo del tiempo.
- **Artículo:** cada elemento que forma parte de la colección.
- **Hermandad o agrupación:** entidad cofrade relacionada con un artículo.
- **Figuras:** imágenes o representaciones de los titulares, tanto principales como secundarios.
- **Localidad:** lugar de procedencia del artículo.
- **Banda:** formación musical relacionada con una hermandad o agrupación.
- **Colaborador:** persona o negocio que aporta artículos a la colección.
- **Adquisición:** incorporación de un nuevo artículo a la colección.

---

## 1. 📖 Descripción del proyecto

**Colección Cofrade** es un proyecto personal dedicado a reunir, organizar y conservar artículos relacionados con la Semana Santa.

La colección comenzó en 2019 y actualmente cuenta con **1.065 artículos** de diferentes hermandades, agrupaciones y localidades.

El objetivo principal es conseguir en 2028 un Guinness World Record con la colección cofrade más grande del mundo, alcanzando un mínimo de **100.000 artículos**.

El proyecto permite mostrar parte de la colección, consultar información sobre los artículos y disponer de un formulario de contacto.

## 2. 🎯 Objetivos del proyecto

Los objetivos principales son:

- Crear una página web para presentar mi colección cofrade.
- Organizar los artículos y sus características.
- Mostrar información sobre las hermandades y agrupaciones.
- Incorporar imágenes relacionadas con la Semana Santa.
- Utilizar HTML5 para estructurar correctamente el contenido.
- Aplicar CSS3 para mejorar el diseño y la presentación.
- Incorporar contenido multimedia mediante audio y vídeo.
- Crear formularios para recoger información de los visitantes.
- Trabajar con documentos XML, DTD y XSD.
- Mantener actualizada la información de la colección.
- Alcanzar el objetivo de 100.000 artículos en 2028.

## 3. 🌐 Contenido de la página web

El proyecto está organizado en tres páginas principales:

### Inicio — `proyecto/index.html`

Es la página principal de la colección.

Incluye:

- Presentación personal de la colección.
- Información sobre el objetivo Guinness World Records.
- Indicador de progreso mediante la etiqueta HTML `<progress>`.
- Historial de recepción de artículos.
- Imágenes relacionadas con la Semana Santa.
- Reproducción de audio y vídeo.
- Información adicional mediante elementos desplegables.

### Artículos — `proyecto/articulos.html`

Esta página está destinada a mostrar y organizar los artículos de la colección.

Permite consultar información relacionada con los distintos elementos y sus características.

### Contacto — `proyecto/contacto.html`

Contiene un formulario para que los visitantes puedan facilitar sus datos y seleccionar información relacionada con la colección.

El formulario incorpora campos obligatorios y validaciones HTML5.

**Importante:** el formulario está preparado en HTML, pero todavía no está conectado a un servidor ni dispone de un sistema de almacenamiento de datos.

## 4. 📦 Tipos de artículos de la colección

La colección incluye diferentes elementos relacionados con la Semana Santa:

- Estampitas.
- HolyCards.
- Álbumes y sobres de HolyCards.
- Posters.
- Calendarios cofrades.
- Medallitas.
- Medallas de hermandades.
- Rosarios.
- Pulseras.
- Balconeras de tela.
- Imanes.
- Libros.
- Revistas.
- Programas de Semana Santa.
- Anuarios.
- Boletines.
- Pins.
- Llaveros.

### Datos de los artículos

Para llevar un control de la colección se utilizan datos como:

- Fecha de adquisición.
- Número de artículo de la colección.
- Tipo de artículo.
- Hermandad o agrupación.
- Figuras relacionadas.
- Localidad.
- Música o banda, cuando corresponda.

La fecha de adquisición permite conocer cuándo se incorporó cada artículo.

El número de artículo permite llevar un control de los elementos que forman parte de la colección.

## 5. 💻 Tecnologías utilizadas

En el desarrollo del proyecto se han utilizado las siguientes tecnologías:

| Tecnología | Utilización |
|---|---|
| HTML5 | Estructura y contenido de las páginas web. |
| CSS3 | Diseño, colores, distribución y presentación. |
| XML | Organización de los datos de los artículos. |
| DTD | Definición de la estructura permitida en el XML. |
| XSD | Validación de los datos y sus características. |
| Java | Desarrollo del programa de validación XML. |
| Visual Studio Code | Edición y desarrollo del proyecto. |
| Git | Control de versiones. |
| GitHub | Almacenamiento y publicación del repositorio. |

## 6. 📁 Estructura del proyecto

La organización general del proyecto es la siguiente:

```text
Proyecto-integrador-LM2026/
│
├── .gitignore
├── README.md
│
├── img/
│   ├── ap humildad.jpg
│   ├── cristo cigarreras.jpg
│   ├── cristo macarena.jpg
│   ├── cristo san esteban.jpg
│   ├── cristo y virgen de triana.jpg
│   ├── cristo y virgen los panaderos.jpg
│   ├── cristo y virgen san gonzalo.jpg
│   ├── escudo humildad sevilla este.png
│   ├── estrella cofrade.png
│   ├── Favicon.png
│   ├── guinness rold record 2027.png
│   ├── gwr_2027.jpg
│   ├── jesus.png
│   ├── libro-gwr.jpg
│   ├── san pablo.jpg
│   └── virgen macarena.jpg
│
└── proyecto/
    ├── .gitignore
    ├── index.html
    ├── articulos.html
    ├── contacto.html
    ├── datos.xml
    ├── datos.dtd
    ├── datos.xsd
    │
    ├── CSS/
    │   ├── estilos.css
    │   ├── index.css
    │   ├── articulos.css
    │   └── contacto.css
    │
    └── media/
        ├── saeta_cristo_san_isidoro.mp3
        ├── saeta_cristo_san_isidoro.ogg
        ├── saeta_cristo_san_isidoro.mp4
        └── saeta_cristo_san_isidoro.webm
```

## 7. 📋 Organización y seguimiento

El proyecto se ha desarrollado progresivamente durante el curso académico 2026/2027.

Para organizar el trabajo se han utilizado carpetas independientes para las imágenes, las hojas de estilo, los documentos XML y los archivos multimedia.

También se ha utilizado Git para controlar los cambios realizados y GitHub para conservar el repositorio.

El historial de versiones permite consultar las modificaciones y la evolución del proyecto.

## 8. 📚 Evolución del proyecto por unidades didácticas

El proyecto se ha ido ampliando a medida que se han trabajado los contenidos de la asignatura.

### UD1-UD2

Inicio del proyecto y creación de la estructura básica de la página web.

### UD3

Ampliación del contenido y organización de la información mediante HTML.

### UD5

Incorporación de tablas y formularios para presentar información y recoger datos.

### UD6-UD7

Mejora de la estructura semántica HTML5 e incorporación de contenido multimedia, figuras, preguntas frecuentes y estilos CSS externos.

Cada unidad ha permitido ampliar las funcionalidades y mejorar la presentación de la colección.

## 9. 📝 UD5: Tablas y formularios

Durante esta unidad se trabajó con tablas HTML y formularios.

### Tablas

Se utilizaron para organizar y presentar información de forma estructurada.

### Formularios

El formulario de contacto incluye distintos campos:

- Nombre.
- Correo electrónico.
- Teléfono.
- Selección de artículos.
- Cantidad.
- Mensaje.

Se han utilizado atributos de validación HTML5 como:

- `required`: establece que un campo es obligatorio.
- `maxlength`: limita la longitud máxima.
- `minlength`: establece una longitud mínima.
- `pattern`: permite definir un patrón de validación.
- `min` y `max`: establecen valores mínimos y máximos.

### Métodos GET y POST

- **GET:** envía los datos mediante la dirección URL.
- **POST:** envía los datos en el cuerpo de la petición HTTP.

El método POST no cifra los datos por sí mismo. Para proteger la comunicación es necesario utilizar HTTPS.

En este proyecto el formulario utiliza `action="#"` y `method="post"`, pero no está conectado a un servidor.

### Validación HTML

Se ha utilizado el validador del W3C para comprobar los documentos HTML.

| Archivo | Resultado |
|---|---|
| `articulos.html` | Sin errores. |
| `contacto.html` | Sin errores. |

## 10. 🎬 UD6-UD7: HTML5 semántico y CSS

En esta unidad se amplió el proyecto mediante elementos semánticos y contenido multimedia.

### Estructura semántica

Se han utilizado elementos HTML5 como:

- `<header>`: cabecera de la página.
- `<nav>`: navegación.
- `<main>`: contenido principal.
- `<section>`: agrupación de contenido relacionado.
- `<article>`: contenido independiente.
- `<aside>`: información complementaria.
- `<footer>`: pie de página.

Se evita utilizar etiquetas antiguas de presentación y se separa el contenido del diseño mediante hojas de estilo externas.

### Figuras e imágenes

Se han utilizado los elementos:

- `<figure>` para agrupar contenido visual.
- `<figcaption>` para añadir una descripción a las figuras.

### Audio

Se ha incorporado una saeta relacionada con el Cristo de las Tres Caídas de San Isidoro.

Se ofrecen dos formatos:

- MP3.
- OGG.

Se utiliza la etiqueta `<audio>` con el atributo `controls` para permitir la reproducción.

### Vídeo

También se ha incorporado un vídeo relacionado con la misma saeta.

Se ofrecen dos formatos:

- MP4.
- WebM.

Se utiliza la etiqueta `<video>` con los atributos `controls`, `preload="metadata"` y `poster`.

### Preguntas frecuentes

Se han incorporado elementos:

- `<details>` para mostrar información desplegable.
- `<summary>` para identificar el contenido de cada apartado.

Uno de los apartados aparece abierto inicialmente mediante el atributo `open`.

### Indicador de progreso

Se utiliza la etiqueta `<progress>` para representar el avance hacia el objetivo de 100.000 artículos.

El estado actual es:

- **Artículos registrados:** 1.065.
- **Objetivo:** 100.000.
- **Progreso mostrado:** 1 %.

### Hojas de estilo CSS

Los estilos se encuentran separados del HTML mediante hojas de estilo externas:

- `estilos.css`
- `index.css`
- `articulos.css`
- `contacto.css`

Esta separación facilita el mantenimiento y la organización del diseño.

## 11. 👨‍💻 Autor

**Martín Alexey Motilla Ayuso**

- GitHub: [martinmotilla](https://github.com/martinmotilla)
- Ciclo formativo: 1.º DAM.
- Centro educativo: MEDAC.
- Asignatura: Lenguaje de Marcas y Sistemas de Gestión de Información.
- Curso académico: 2026/2027.

Este proyecto forma parte de mi aprendizaje como estudiante de Desarrollo de Aplicaciones Multiplataforma y representa también una afición personal por el mundo cofrade.

## 12. 📖 Palabra del día

### LEGADO

Un legado es aquello que dejamos como recuerdo o enseñanza para las generaciones futuras.

Mi colección representa un proyecto personal en el que cada artículo conserva una historia, una hermandad, una localidad o un recuerdo relacionado con la Semana Santa.

En 2028 lo consigo. 🏆