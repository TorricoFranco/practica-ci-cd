# Proyecto VM - Docker & CI/CD

## Este proyecto es una práctica donde se utiliza Docker para contenerizar una aplicación Node.js y GitHub Actions para automatizar tareas de integración continua como instalación de dependencias y ejecución de tests.

## Tecnologías usadas

- Node.js
- Docker
- GitHub Actions


## Estructura

```text
proyecto_vm/
├── Dockerfile
├── app.js
├── package.json
└── .github/
    └── workflows/
        └── ci.yml
```


## Uso con Docker

Este proyecto utiliza Docker para ejecutar la aplicación Node.js en un contenedor.

### Construir la imagen
docker build -t mi-app .

### Ejecutar el contenedor
docker run -p 8080:3000 mi-app

Luego abrir en el navegador:
http://localhost:8080


## Integración continua

El proyecto utiliza GitHub Actions para:

- Instalar dependencias (`npm install`)
- Ejecutar tests (`npm test`)

El workflow se ejecuta automáticamente en cada push.
