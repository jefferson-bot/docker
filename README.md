# Documentacion general del proyecto Docker

Este repositorio agrupa los recursos de la practica de despliegue de aplicaciones y servicios en contenedores Docker del curso SENA CIES. El proyecto principal es la tienda web; tambien se incluye una carpeta preparada para despliegue en un servidor. La carpeta `computer-use-for-agy` no forma parte de esta documentacion.

## Contenido del repositorio

| Carpeta o archivo | Funcion |
|---|---|
| [`tienda-jefferson/`](./tienda-jefferson/) | Proyecto principal. Contiene el frontend, el backend, los archivos Docker Compose y la configuracion de entorno. |
| [`tienda-jefferson/frontend/`](./tienda-jefferson/frontend/) | Aplicacion web desarrollada con React y Vite. Permite consultar y agregar productos. |
| [`tienda-jefferson/backend/`](./tienda-jefferson/backend/) | API REST desarrollada con Node.js y Express. Gestiona los productos y puede usar MySQL o memoria. |
| [`servidor-tienda/`](./servidor-tienda/) | Configuracion y variables utilizadas para ejecutar la version publicada de las imagenes en un servidor. |
| `README.md` | Documentacion general del proyecto, ubicada en la raiz del repositorio. |

> La carpeta `computer-use-for-agy` se excluye deliberadamente de este proyecto documentado.

## Arquitectura general

```text
Navegador
   |
   | http://localhost:8080 en local o puerto 80 en produccion
   v
Frontend React + Nginx
   |
   | Solicitudes HTTP a /api/health y /api/productos
   v
Backend Express + Node.js
   |
   | Conexion por red interna de Docker
   v
MySQL 8.4
   |
   v
Volumen docker mysql_data o datos
```

| Componente | Tecnologia | Puerto interno | Funcion |
|---|---|---|:---:|
| Frontend | React 18, Vite 5 y Nginx | `80` | Muestra la tienda y envia las operaciones al backend. |
| Backend | Node.js 20, Express y mysql2 | `3000` | Expone la API y administra la persistencia de productos. |
| Base de datos | MySQL 8.4 | `3306` | Guarda permanentemente los productos mediante un volumen Docker. |

## Estructura detallada de `tienda-jefferson`

### Archivos de la raiz

| Archivo | Funcion |
|---|---|
| `compose.yaml` | Construye desde el codigo local las imagenes del frontend y backend, y despliega MySQL. Es el archivo principal para desarrollo o prueba local. |
| `compose.prod.yaml` | Usa imagenes publicadas en Docker Hub para desplegar el frontend y backend. Se adapta a despliegues de produccion. |
| `.env.example` | Modelo seguro de variables de entorno sin credenciales reales. |
| `.env` | Variables reales usadas localmente. Esta carpeta esta excluida de Git por `.gitignore`. |
| `README.md` | Documentacion corta del proyecto principal. |
| `.gitignore` | Evita subir dependencias, archivos compilados, logs y archivos `.env`. |

### Carpeta `frontend`

| Elemento | Funcion |
|---|---|
| `src/App.jsx` | Componente principal de React. Consulta salud y productos, y contiene el formulario de registro. |
| `src/App.css` | Estilos visuales de la interfaz, incluyendo estados, formulario y listado. |
| `src/main.jsx` | Punto de entrada de React. Monta `App.jsx` en el elemento `root`. |
| `vite.config.js` | Configuracion del servidor y plugin React de Vite. |
| `index.html` | Plantilla HTML que carga la aplicacion. |
| `package.json` | Dependencias y comandos `dev`, `build` y `preview`. |
| `Dockerfile` | Construye el sitio React en una etapa Node y sirve `dist` con Nginx en una segunda etapa liviana. |
| `.dockerignore` | Excluye archivos innecesarios del contexto de construccion Docker. |

### Carpeta `backend`

| Elemento | Funcion |
|---|---|
| `server.js` | Configura Express, CORS, JSON, la API y la conexion con MySQL. |
| `package.json` | Dependencias de Express, CORS y mysql2; define el comando de inicio. |
| `Dockerfile` | Construye una imagen Node 20 Alpine y ejecuta la API como usuario sin privilegios. |
| `.dockerignore` | Evita incluir dependencias locales, variables de entorno y metadatos innecesarios. |

## Carpeta `servidor-tienda`

Esta carpeta contiene el modelo de configuracion usado para publicar el sistema en un servidor:

| Archivo | Funcion |
|---|---|
| `compose.prod.yaml` | Ejecuta `web-tienda` y `api-tienda` desde Docker Hub, junto con MySQL. |
| `.env` | Contiene el usuario de Docker Hub, nombre de base de datos, usuario, contrasena y nombre de la tienda del servidor. Debe mantenerse fuera de control de versiones y utilizar una contrasena propia. |

`compose.prod.yaml` utiliza estas variables:

| Variable | Uso |
|---|---|
| `DOCKERHUB_USER` | Usuario propietario de las imagenes publicadas. |
| `DB_PASSWORD` | Contraseña root de MySQL. |
| `DB_NAME` | Nombre de la base de datos. |
| `DB_HOST` | Host interno de la base de datos dentro de Docker; normalmente `db`. |
| `DB_USER` | Usuario de MySQL; el proyecto usa `root`. |
| `TIENDA_NOMBRE` | Nombre mostrado por la API y el frontend. |

## API REST

| Metodo | Ruta | Cuerpo | Respuesta |
|---|---|---|---|
| `GET` | `/api/health` | Ninguno | Estado del servicio, nombre de tienda, contenedor y tipo de almacenamiento. |
| `GET` | `/api/productos` | Ninguno | Lista completa de productos. |
| `POST` | `/api/productos` | `{ "nombre": "Producto", "precio": 10000 }` | Crea un producto y devuelve el registro generado. |

Ejemplo de verificacion:

```bash
curl http://localhost:3000/api/health
curl http://localhost:3000/api/productos
```

## Comparativa de despliegues

| Caracteristica | Desarrollo local | Produccion con imagenes |
|---|---|---|
| Archivo Compose | `tienda-jefferson/compose.yaml` | `tienda-jefferson/compose.prod.yaml` o `servidor-tienda/compose.prod.yaml` |
| Frontend | Construido desde `./frontend` | Descargado como `${DOCKERHUB_USER}/web-tienda:2.0` |
| Backend | Construido desde `./backend` | Descargado como `${DOCKERHUB_USER}/api-tienda:2.0` |
| Puerto frontend | `8080` | `80` |
| Puerto API | `3000` | `3000` |
| Construccion | Se compila al ejecutar Compose | No compila codigo en el servidor |
| Uso principal | Cambios y pruebas en la maquina local | Servidor o despliegue publicado |

## Comparativa de almacenamiento

| Modo | Cuando se usa | Persistencia | Comportamiento |
|---|---|---|---|
| MySQL | `DB_HOST` esta definido, como ocurre en Compose | Persistente en volumen Docker | Los productos se conservan al reiniciar los contenedores. |
| Memoria | `DB_HOST` no esta definido | Temporal | Los productos desaparecen al detener o eliminar el contenedor. |

El backend crea automaticamente la tabla `productos` si no existe y agrega tres productos iniciales si la tabla esta vacia.

## Variables de entorno

Ejemplo seguro basado en `.env.example`:

```env
DB_HOST=db
DB_NAME=tienda
DB_USER=root
DB_PASSWORD=cambiar
TIENDA_NOMBRE=Mi tienda
```

| Variable | Obligatoria | Valor esperado |
|---|:---:|---|
| `DB_HOST` | Solo con MySQL | Nombre del servicio Compose, normalmente `db`. |
| `DB_NAME` | Si | Nombre de la base de datos, por ejemplo `tienda`. |
| `DB_USER` | Si | Usuario de MySQL, normalmente `root`. |
| `DB_PASSWORD` | Si | Contraseña de MySQL y credencial que debe reemplazar los valores de ejemplo. |
| `TIENDA_NOMBRE` | No | Nombre visible de la tienda. |
| `DOCKERHUB_USER` | Produccion | Usuario propietario de las imagenes publicadas. |
| `FRONTEND_PORT` | No | Puerto externo del frontend; predeterminado `8080`. |
| `API_PORT` | No | Puerto externo de la API; predeterminado `3000`. |

No incluya contraseñas reales en archivos versionados ni en mensajes de commits.

## Instalacion y ejecucion local

### Requisitos

- Docker
- Docker Compose
- Opcional: Node.js 20 para ejecutar los servicios sin contenedores

### Despliegue con Compose

Desde la carpeta principal del proyecto:

```bash
cd tienda-jefferson
copy .env.example .env
docker compose up -d --build
```

Edite `.env` y cambie `DB_PASSWORD` antes de iniciar los servicios. Luego abra:

- Frontend: http://localhost:8080
- API: http://localhost:3000
- Salud de la API: http://localhost:3000/api/health

### Comandos utiles

| Comando | Funcion |
|---|---|
| `docker compose up -d --build` | Construye las imagenes e inicia los contenedores. |
| `docker compose ps` | Muestra el estado de los servicios. |
| `docker compose logs -f` | Muestra los logs de todos los servicios. |
| `docker compose down` | Detiene y elimina los contenedores y redes. |
| `docker compose down -v` | Tambien elimina los datos persistidos en MySQL. |
| `docker compose exec db mysql -uroot -p` | Abre una consola interactiva de MySQL. |

## Despliegue de produccion

Ejemplo desde `tienda-jefferson`:

```bash
docker compose -f compose.prod.yaml up -d
```

Ejemplo desde `servidor-tienda`:

```bash
docker compose -f compose.prod.yaml pull
docker compose -f compose.prod.yaml up -d
```

La red interna permite que el frontend se comunique con el backend y que el backend se comunique con el servicio `db`. Los puertos externos de MySQL no se exponen en `compose.yaml`; solo pueden comunicarse otros contenedores de la red.

## Imagenes Docker

Los nombres preparados para Docker Hub son:

| Componente | Imagen |
|---|---|
| Backend | `jefferson1027/api-tienda:2.0` |
| Frontend | `jefferson1027/web-tienda:2.0` |

Los nombres deben ajustarse si se usa otra cuenta de Docker Hub.

## Persistencia y volumenes

| Volumen | Compose local | Compose servidor | Datos |
|---|---|---|---|
| `mysql_data` | Si | No | Datos de MySQL de `compose.yaml` y `compose.prod.yaml` dentro de `tienda-jefferson`. |
| `datos` | No | Si | Datos de MySQL en `servidor-tienda/compose.prod.yaml`. |

Eliminar contenedores sin usar `down -v` no elimina automaticamente los datos persistidos. Borrar el volumen si requiere eliminar todos los productos almacenados.

## Detener y reiniciar

```bash
docker compose stop
docker compose start
```

Para un reinicio completo sin borrar datos:

```bash
docker compose down
docker compose up -d --build
```

## Solucion de problemas

| Problema | Revision |
|---|---|
| El frontend no carga | Verifique `docker compose ps` y abra http://localhost:8080. |
| La API no responde | Consulte `docker compose logs backend` o revise el puerto `3000`. |
| MySQL tarda en iniciar | El backend espera hasta 30 intentos y realiza reintentos cada tres segundos. Revise los logs de `db` y `backend`. |
| Error de contraseña | Confirme que `DB_PASSWORD` coincide en `MYSQL_ROOT_PASSWORD` y en la configuracion del backend. |
| Los datos desaparecieron | Puede haber sido eliminado el volumen o el backend estar ejecutandose sin `DB_HOST`. |
| Puerto ocupado | Cambie `FRONTEND_PORT` o `API_PORT` en `.env` y vuelva a iniciar Compose. |
| Imagen antigua | Ejecute `docker compose pull` para produccion o `docker compose up -d --build` para reconstruir localmente. |

## Buenas practicas

- Cambiar siempre las contraseñas de los archivos de ejemplo.
- Mantener `.env` fuera de Git.
- Usar etiquetas de imagen versionadas.
- Revisar logs antes de reiniciar o eliminar volumenes.
- Crear una copia de seguridad de MySQL antes de borrar `mysql_data` o `datos`.
- No exponer directamente el puerto `3306` mientras no sea necesario.
- Eliminar o restaurar el volumen solo cuando se haya confirmado que se pueden perder los datos.

## Autor

Jefferson Andres Valderrama Murcia  
Curso: Despliegue de Aplicaciones y Servicios en Contenedores Docker  
SENA CIES · Ficha 3663942
