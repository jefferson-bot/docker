# Tienda de Jefferson

Aplicación web de tienda desarrollada para el curso **Despliegue de Aplicaciones y Servicios en Contenedores Docker** (SENA · CIES). Incluye un frontend en React, una API REST en Node.js y una base de datos MySQL para guardar los productos.

## Requisitos

- Docker
- Docker Compose

## Cómo desplegar

1. Clona el repositorio y entra en la carpeta del proyecto.
2. Copia `.env.example` como `.env` y completa sus valores. Cambia `DB_PASSWORD` por una contraseña segura.
3. Construye las imágenes e inicia los servicios:

   ```bash
   docker compose up -d --build
   ```

4. Abre [http://localhost:8080](http://localhost:8080).

Para detener los servicios, ejecuta `docker compose down`. Los datos de MySQL se conservan en el volumen `mysql_data`.

## Servicios y puertos

| Servicio | Imagen / tecnología | Puerto |
|---|---|---|
| Frontend | React + Vite, servido con Nginx | `8080:80` |
| Backend | Node.js + Express | `3000:3000` |
| Base de datos | `mysql:8.4` | `3306` (solo red interna de Docker) |
| Adminer | `adminer:latest` (cliente web BD) | `8081:8080` |

## API

- `GET /api/health`: estado de la API y tipo de almacenamiento.
- `GET /api/productos`: lista los productos.
- `POST /api/productos`: agrega un producto con `nombre` y `precio`.

## Imágenes en Docker Hub

Las imágenes de la aplicación (etiqueta `3.0`) están publicadas en Docker Hub:

- [Backend (`jefferson1027/api-tienda:3.0`)](https://hub.docker.com/r/jefferson1027/api-tienda)
- [Frontend (`jefferson1027/web-tienda:3.0`)](https://hub.docker.com/r/jefferson1027/web-tienda)

## Autor

Jefferson Andres Valderrama Murcia · Ficha 3663942
