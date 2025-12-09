# Final – Ingeniería de Software

Trabajo práctico final de la materia **Ingeniería de Software**.  

- Creación de un proyecto local
- Versionado con Git
- Contenerización con Docker

---

## Descripción del proyecto

El proyecto consiste en una aplicación web básica desarrollada en **HTML** que muestra:
- Nombre del alumno
- Número de legajo


---

## 📁 Estructura del proyecto

```text
final-ingenieria-fernandez-kalil/
│
├── index.html
├── Dockerfile
└── README.md

## Tecnologías usadas
- Git / GitHub
- Docker
- HTML

## Cómo ejecutar y probar el proyecto

1. Clonar el repositorio
2. Construir la imagen:
    docker build -t final-ingenieria .
    ```bash
3. Ejecutar el contenedor:
    ```bash
    docker run -p 8080:80 final-ingenieria
4. Visitar en el navegador:
    ```bash
    http://localhost:8080

