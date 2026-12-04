# Tienda de Jefferson

Aplicacion web de tienda desarrollada para el curso **Despliegue de Aplicaciones y Servicios en Contenedores Docker** (SENA CIES). El proyecto permite consultar y registrar productos, y muestra el estado de la API y el almacenamiento utilizado.

La aplicacion esta compuesta por un frontend en React, una API REST en Node.js y una base de datos MySQL. Docker Compose inicia y conecta los servicios en una red privada.

## Contenido

- [Arquitectura](#arquitectura)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Funciones de cada componente](#funciones-de-cada-componente)
- [Requisitos](#requisitos)
- [Puesta en marcha con Docker Compose](#puesta-en-marcha-con-docker-compose)
- [Uso de la aplicacion](#uso-de-la-aplicacion)
- [API REST](#api-rest)
- [Configuracion](#configuracion)
- [Comandos habituales](#comandos-habituales)
- [Ejecucion sin Docker](#ejecucion-sin-docker)
- [Imagenes publicadas](#imagenes-publicadas)
- [Solucion de problemas](#solucion-de-problemas)
- [Seguridad y datos](#seguridad-y-datos)

## Arquitectura

```text
Navegador
   |  http://localhost:8080
   v
Frontend React servido por Nginx
   |  solicitudes HTTP a http://localhost:3000
   v
API REST Node.js + Express
   |  red interna de Docker, servicio "db":3306
   v
MySQL 8.4
   |
   +-- volumen persistente: mysql_data

Adminer (solo en compose.yaml) ----> MySQL
   http://localhost:8081
```

Los contenedores se comunican mediante la red que Compose crea automaticamente. Dentro de esa red, el backend encuentra a MySQL usando el nombre de servicio `db`; no necesita conocer la direccion IP del contenedor. El puerto `3306` de MySQL no se publica en el equipo anfitrion.

El navegador usa los puertos publicados de la maquina: `8080` para la pagina y `3000` para la API. Adminer proporciona una interfaz web opcional para revisar la base de datos.

## Estructura del proyecto

```text
tienda-jefferson/
├── backend/
│   ├── server.js             # API, rutas y conexion con MySQL
│   ├── package.json          # Dependencias y comando de inicio
│   ├── package-lock.json     # Versiones fijadas de dependencias
│   ├── Dockerfile            # Imagen del backend
│   └── .dockerignore         # Archivos excluidos del build del backend
├── frontend/
│   ├── src/
│   │   ├── App.jsx           # Interfaz, consulta y formulario de productos
│   │   ├── App.css           # Estilos de la pagina
│   │   └── main.jsx          # Punto de entrada de React
│   ├── index.html            # Documento HTML inicial de Vite
│   ├── vite.config.js        # Configuracion de Vite
│   ├── package.json          # Dependencias y comandos del frontend
│   ├── package-lock.json     # Versiones fijadas de dependencias
│   ├── Dockerfile            # Build de React y servidor Nginx
│   └── .dockerignore         # Archivos excluidos del build del frontend
├── compose.yaml              # Desarrollo local; incluye Adminer
├── compose.prod.yaml         # Variante sin Adminer y con puertos configurables
├── .env.example              # Plantilla de variables para el entorno local
├── .gitignore                # Excluye .env, dependencias y archivos generados
└── README.md                 # Esta documentacion
```

## Funciones de cada componente

### Frontend

El frontend esta construido con React 18 y Vite. Muestra el nombre de la tienda, el estado de la API, la lista de productos y un formulario para registrar nuevos productos.

- `src/App.jsx` consulta `/api/health` y `/api/productos` al cargar la pagina.
- Al enviar el formulario, realiza una solicitud `POST` a la API y vuelve a cargar la lista.
- Los precios se presentan con formato numerico de Colombia.
- Si no puede conectarse a la API, la pagina muestra un mensaje de error.
- La URL predeterminada de la API en el navegador es `http://localhost:3000`.
- `src/main.jsx` monta el componente principal y carga los estilos.
- `Dockerfile` compila el sitio en una etapa Node y copia los archivos resultantes a una imagen ligera de Nginx.

### Backend

El backend usa Node.js 20, Express y `mysql2`. Expone las rutas de salud y productos, habilita CORS para las solicitudes del frontend y acepta cuerpos JSON.

- Si esta configurado `DB_HOST`, conecta con MySQL y guarda los productos en la base de datos.
- Si no esta configurado `DB_HOST`, utiliza almacenamiento en memoria; los datos se pierden al reiniciar el proceso.
- Cuando MySQL esta habilitado, la API reintenta la conexion hasta 30 veces, con pausas de tres segundos.
- Crea la tabla `productos` si aun no existe.
- Inserta tres productos de ejemplo solo cuando la tabla esta vacia.
- Su `Dockerfile` instala dependencias de produccion y ejecuta Node con el usuario sin privilegios `node`.

### MySQL

Compose usa la imagen `mysql:8.4`. La base de datos guarda los productos y utiliza el volumen nombrado `mysql_data` para que sobrevivan a la recreacion de los contenedores.

El healthcheck de MySQL permite que el backend espere hasta que la base de datos este lista. En el archivo local, Adminer tambien espera a que el healthcheck sea satisfactorio.

### Adminer

Adminer es una herramienta web incluida unicamente en `compose.yaml`. Permite consultar la base de datos desde el navegador y no forma parte de la aplicacion de produccion descrita en `compose.prod.yaml`.

## Requisitos

- Docker Desktop actualizado, con Docker Compose disponible mediante `docker compose`.
- Puertos locales libres: `8080` para el frontend, `3000` para la API y `8081` para Adminer.
- Conexion a Internet la primera vez, para descargar las imagenes base y dependencias de construccion.

Verifica la instalacion:

```powershell
docker --version
docker compose version
```

## Puesta en marcha con Docker Compose

Ejecuta estos pasos desde una terminal en la carpeta `tienda-jefferson`.

### 1. Crear la configuracion local

En PowerShell:

```powershell
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
notepad .env
```

Cambia `DB_PASSWORD=cambiar` por una contrasena propia antes de iniciar los contenedores. Puedes ajustar tambien `DB_NAME` y `TIENDA_NOMBRE`. El comando no reemplaza un `.env` que ya exista.

> No subas el archivo `.env` a GitHub. Usa `.env.example` para compartir una plantilla sin credenciales reales.

### 2. Revisar la configuracion de Compose

```powershell
docker compose -f compose.yaml config
```

El comando muestra la configuracion final que Compose utilizara. Si informa que falta `DB_PASSWORD`, revisa que hayas creado `.env` y que la variable tenga un valor.

### 3. Construir e iniciar los servicios

```powershell
docker compose -f compose.yaml up -d --build
```

La primera ejecucion puede tardar mientras Docker descarga imagenes e instala dependencias. La opcion `-d` deja los servicios ejecutandose en segundo plano y `--build` reconstruye las imagenes de la aplicacion.

### 4. Comprobar el estado

```powershell
docker compose -f compose.yaml ps
docker compose -f compose.yaml logs -f
```

Espera a que MySQL aparezca como saludable y revisa que el backend indique que se conecto a la base de datos. Para salir del seguimiento de logs usa `Ctrl+C`; esto no detiene los contenedores.

### 5. Abrir la aplicacion

- Tienda: [http://localhost:8080](http://localhost:8080)
- API: [http://localhost:3000/api/health](http://localhost:3000/api/health)
- Adminer: [http://localhost:8081](http://localhost:8081)

### 6. Ingresar a MySQL desde Adminer (opcional)

En la pantalla de Adminer utiliza:

| Campo | Valor |
|---|---|
| Sistema | MySQL |
| Servidor | `db` |
| Usuario | `root` |
| Contrasena | El valor configurado en `DB_PASSWORD` |
| Base de datos | El valor de `DB_NAME`, normalmente `tienda` |

El nombre `db` funciona desde Adminer porque ambos contenedores estan conectados a la red de Compose. No uses `localhost` como servidor de MySQL dentro de Adminer.

## Uso de la aplicacion

Al abrir la tienda, el navegador solicita el estado de la API y la lista de productos. Si MySQL esta disponible y la tabla esta vacia, veras tres productos iniciales. Completa el nombre y el precio en el formulario y selecciona **Agregar** para registrar otro producto.

En modo MySQL, los registros quedan guardados en el volumen `mysql_data`. En modo memoria, se mantienen solo mientras el backend siga activo.

## API REST

La API local esta disponible en `http://localhost:3000`.

| Metodo | Ruta | Funcion | Respuesta esperada |
|---|---|---|---|
| `GET` | `/api/health` | Informa estado, tienda, contenedor y almacenamiento. | `200 OK` |
| `GET` | `/api/productos` | Devuelve todos los productos. | `200 OK` y un arreglo JSON |
| `POST` | `/api/productos` | Registra un producto con nombre y precio. | `201 Created` |

Ejemplo de producto:

```json
{
  "nombre": "Producto de ejemplo",
  "precio": 12500
}
```

Ejemplos de consulta:

```powershell
curl.exe http://localhost:3000/api/health
curl.exe http://localhost:3000/api/productos
```

Ejemplo de registro desde PowerShell:

```powershell
$producto = @{ nombre = "Producto de ejemplo"; precio = 12500 } | ConvertTo-Json
Invoke-RestMethod -Uri http://localhost:3000/api/productos -Method Post -ContentType "application/json" -Body $producto
```

Si falta `nombre` o `precio`, la API responde `400 Bad Request`. Si ocurre un error al consultar o guardar en MySQL, responde `500` con un mensaje y el codigo del error.

## Configuracion

### Variables usadas por Compose

| Variable | Uso | Valor predeterminado |
|---|---|---|
| `DB_PASSWORD` | Contrasena root de MySQL. Es obligatoria para iniciar los servicios. | Sin valor; debe configurarse |
| `DB_NAME` | Nombre de la base de datos creada por MySQL. | `tienda` |
| `TIENDA_NOMBRE` | Nombre que la API entrega al frontend. | `Tienda SENA` |
| `FRONTEND_PORT` | Puerto del equipo anfitrion para el frontend en `compose.prod.yaml`. | `8080` |
| `API_PORT` | Puerto del equipo anfitrion para la API en `compose.prod.yaml`. | `3000` |

En ambos archivos Compose, el backend usa `db` como host, `3306` como puerto interno y `root` como usuario. Aunque `DB_HOST` y `DB_USER` aparecen en `.env.example`, los valores del backend estan definidos directamente en Compose.

El frontend actualmente usa `http://localhost:3000` como direccion predeterminada de la API. Si cambias `API_PORT` o publicas la tienda en otro servidor, tambien debes configurar la URL de la API para la compilacion del frontend; cambiar solo `API_PORT` no actualiza la direccion incluida en los archivos estaticos.

### Diferencias entre los archivos Compose

| Archivo | Uso | Servicios | Puertos publicados |
|---|---|---|---|
| `compose.yaml` | Desarrollo y pruebas locales. | MySQL, backend, frontend y Adminer. | Frontend `8080`, API `3000`, Adminer `8081`; MySQL solo en red interna. |
| `compose.prod.yaml` | Variante sin Adminer y con puertos externos configurables. | MySQL, backend y frontend. | Frontend `${FRONTEND_PORT:-8080}` y API `${API_PORT:-3000}`; MySQL solo en red interna. |

**Nota:** actualmente los dos archivos construyen el backend y el frontend desde `./backend` y `./frontend`. Aunque el segundo se llama `compose.prod.yaml`, no descarga las imagenes de Docker Hub por si solo.

## Comandos habituales

Ejecuta estos comandos desde la carpeta del proyecto:

```powershell
# Ver estado de los servicios
docker compose ps

# Ver logs de todos los servicios
docker compose logs -f

# Ver logs solo del backend
docker compose logs -f backend

# Reconstruir e iniciar tras cambiar codigo
docker compose up -d --build

# Detener y eliminar contenedores y red, conservar datos
docker compose down

# Detener y eliminar tambien la base de datos persistida
docker compose down -v
```

**Atencion:** `docker compose down -v` elimina el volumen `mysql_data` y con el todos los productos guardados. Usalo solo si quieres borrar esos datos.

Para iniciar la variante sin Adminer:

```powershell
docker compose -f compose.prod.yaml up -d --build
```

## Ejecucion sin Docker

Esta opcion sirve para desarrollo. Requiere Node.js 20 instalado y una base MySQL disponible si quieres persistencia.

### Backend en memoria

Abre una terminal en `backend` y ejecuta:

```powershell
npm ci
npm start
```

Sin `DB_HOST`, la API utiliza datos en memoria en `http://localhost:3000`.

### Frontend

En otra terminal, desde `frontend`, ejecuta:

```powershell
npm ci
npm run dev
```

Vite muestra en la terminal la direccion de desarrollo, normalmente [http://localhost:5173](http://localhost:5173). Para que el frontend cargue productos, la API debe estar activa en `http://localhost:3000`.

## Imagenes publicadas

Hay imagenes de la aplicacion publicadas en Docker Hub con la etiqueta `3.0`:

- Backend: [`jefferson1027/api-tienda:3.0`](https://hub.docker.com/r/jefferson1027/api-tienda)
- Frontend: [`jefferson1027/web-tienda:3.0`](https://hub.docker.com/r/jefferson1027/web-tienda)

Los archivos `compose.yaml` y `compose.prod.yaml` de esta carpeta siguen construyendo desde el codigo local; para usar las imagenes publicadas habria que configurar un archivo Compose que las referencie explicitamente.

## Solucion de problemas

| Problema | Que revisar |
|---|---|
| Compose dice que falta `DB_PASSWORD` | Confirma que `.env` existe en esta carpeta y contiene `DB_PASSWORD` con un valor no vacio. |
| La API tarda o no inicia | Ejecuta `docker compose logs backend db`; revisa la contrasena, el nombre de la base de datos y el estado de MySQL. |
| La pagina carga, pero no muestra productos | Comprueba `http://localhost:3000/api/health` y `http://localhost:3000/api/productos`; revisa que el backend este activo. |
| El frontend indica que no conecta con la API | Verifica que el puerto `3000` este libre y que el backend este publicado en ese puerto. |
| Puerto ocupado | Deten el programa que lo utiliza o ajusta `FRONTEND_PORT`/`API_PORT` al usar `compose.prod.yaml`. Para `compose.yaml`, los puertos son fijos en el archivo. |
| MySQL no esta listo | Consulta `docker compose ps` y `docker compose logs db`; espera a que el healthcheck termine. |
| Los productos desaparecieron | Verifica que no se haya ejecutado `docker compose down -v` y que el backend este usando MySQL en vez de memoria. |
| Los cambios de codigo no aparecen | Ejecuta `docker compose up -d --build` para reconstruir las imagenes. |

## Seguridad y datos

- No publiques `.env` ni incluyas contrasenas reales en commits.
- `.env.example` contiene valores de ejemplo; reemplaza la contrasena antes de iniciar.
- `DB_PASSWORD` se usa como contrasena root de MySQL. Para un entorno real, es preferible crear un usuario de base de datos con permisos limitados.
- No se publica el puerto `3306` en el equipo anfitrion; MySQL se alcanza desde los otros servicios de Compose.
- Los datos persisten en `mysql_data` hasta que elimines ese volumen.

## Autor

Jefferson Andres Valderrama Murcia · Ficha 3663942 · SENA CIES
