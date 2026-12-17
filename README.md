# Dominar Docker

Curso de Docker en español en una sola página web, de cero a experto. Explica las piezas con una cocina: el Dockerfile es la receta, la imagen es el plato envasado, el contenedor es el plato servido y el volumen es la nevera.

**Verlo:** https://jorgeasen.github.io/docker-course/

**Curso relacionado:** [Dominar CI/CD](https://jorgeasen.github.io/cicd-course/)

## Contenido

| Bloque | Qué cubre |
|---|---|
| Fundamentos | Qué es Docker, imágenes, contenedores, volúmenes, redes y Compose |
| Práctica guiada | Una app con datos persistentes, su copia y su restauración |
| Operación | Seguridad y diagnóstico de averías |
| Nube | Opciones gratuitas y baratas, y el camino a un VPS |
| Caso de estudio | Privado: cifrado, se abre con un código de acceso |
| Ejercicios y test | 10 ejercicios con progreso y 10 preguntas |
| Referencia | CV, errores en entrevistas, glosario, chuleta y certificaciones |

## Arquitectura y tecnologías

Un único `index.html` estático, sin compilación ni dependencias: HTML, CSS y JavaScript embebidos, y fuentes de Google Fonts. El tema, los ejercicios y las respuestas se guardan en `localStorage`.

La sección privada va cifrada con AES-256-GCM y una clave derivada con PBKDF2-SHA256 (600 000 iteraciones). El navegador la descifra con Web Crypto; ni el código de acceso ni el texto están en este repositorio.
