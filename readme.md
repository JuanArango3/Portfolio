# Portafolio Personal

Este es el repositorio de mi portafolio personal, desarrollado utilizando Astro.

## Tecnologías Utilizadas

- **Astro**: Framework para la construcción de sitios web rápidos y modernos.
- **SCSS**: Preprocesador CSS para estilos más mantenibles y organizados.
- **JavaScript/TypeScript**: Lenguajes de programación utilizados para la lógica del sitio.

## Despliegue

El sitio está hosteado en: [https://jmarango.lat/](https://jmarango.lat/)

## Estructura del Proyecto

- `src/`: Contiene todos los archivos fuente del proyecto.
    - `components/`: Componentes reutilizables.
    - `layouts/`: Plantillas de diseño.
    - `pages/`: Páginas del sitio.
    - `styles/`: Archivos de estilos globales y específicos.
## Docker

```bash
docker build -t portfolio .
docker run -p 8080:8080 portfolio
```

Compila el sitio con Astro y lo sirve como estático con el `httpd` de BusyBox (imagen final de ~3 MB) en el puerto 8080.
