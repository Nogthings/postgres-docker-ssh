Este documento contiene todos los pasos para configurar y gestionar un motor de Docker que se ejecuta en un servidor remoto (Ubuntu ARM) desde una máquina local con Windows, sin necesidad de instalar Docker Desktop ni de tener permisos de administrador.

La conexión se realiza de forma segura a través de un túnel SSH.

## 1. Prerrequisitos

- Un servidor Linux (ej. Ubuntu) con Docker instalado y funcionando.
- Acceso SSH a dicho servidor mediante autenticación con llave (archivo `.pem`).
- Una máquina local con Windows y la terminal PowerShell.

## 2. Configuración Inicial (Solo se hace una vez)

Estos pasos preparan tu máquina Windows con las herramientas necesarias.

### 2.1. Descargar el Cliente de Docker (CLI)

Como no podemos instalar Docker Desktop, descargaremos únicamente el cliente de línea de comandos.

1.  Ve a la página oficial de descargas de binarios de Docker:
    [https://download.docker.com/win/static/stable/x86_64/](https://download.docker.com/win/static/stable/x86_64/)

2.  Descarga el archivo `.zip` de la versión más reciente (ej. `docker-24.0.6.zip`).

3.  Crea una carpeta permanente en tu computadora, por ejemplo: `C:\Users\TuUsuario\docker-cli`.

4.  Descomprime el contenido del archivo `.zip` dentro de esa carpeta. Debes verificar que el archivo `docker.exe` se encuentre directamente dentro de la ruta que creaste.

## 3. Flujo de Trabajo para Gestionar Docker

Sigue estos pasos cada vez que abras una nueva terminal PowerShell para gestionar los contenedores.

### Paso 1: Abrir la Terminal PowerShell
Inicia una nueva sesión de PowerShell en tu máquina Windows.

### Paso 2: Añadir el Cliente Docker al PATH de la Sesión

Este comando le permite a PowerShell encontrar el archivo `docker.exe`.

```powershell
# Reemplaza la ruta con la ubicación donde descomprimiste los archivos
$env:PATH = "C:\Users\TuUsuario\docker-cli;" + $env:PATH
```

### Paso 3: Iniciar el Túnel SSH para Docker

Este comando crea la conexión segura y la mantiene activa. **Este terminal debe permanecer abierto durante toda tu sesión de trabajo con Docker.**

```powershell
# Reemplaza los placeholders con tus datos reales
ssh -o ServerAliveInterval=60 -L localhost:2375:/var/run/docker.sock usuario@IP_DEL_SERVIDOR -i /ruta/completa/a/tu/llave.pem
```
- `ServerAliveInterval=60`: Mantiene la conexión activa enviando una señal cada 60 segundos.

### Paso 4: Apuntar el Cliente Docker al Túnel

Vuelve a tu primera terminal de PowerShell (o abre una nueva y repite el Paso 2) y ejecuta este comando.

```powershell
$env:DOCKER_HOST = "tcp://localhost:2375"
```
Este comando le dice a Docker que envíe todos los comandos a través del túnel.

### Paso 5: ¡Listo! Verifica y Gestiona

Ahora puedes gestionar tu servidor Docker remoto.
```powershell
# Verifica la conexión (busca OS: Ubuntu y Arch: aarch64)
docker info

# Lista los contenedores
docker ps -a
```

## 4. Conexión a Servicios (Ej. Base de Datos PostgreSQL)

Para conectar una aplicación local o un gestor de BD al contenedor de PostgreSQL que corre en el servidor.

### Paso 1: Iniciar el Túnel SSH para la Base de Datos

Este es un túnel **diferente** al de la gestión de Docker. Su propósito es reenviar un puerto de tu PC al puerto de la base de datos en el servidor. **Este terminal debe permanecer abierto mientras necesites la conexión a la BD.**

```powershell
# Reenvía el puerto local 5433 al puerto 5432 del servidor
ssh -o ServerAliveInterval=60 -L 5433:localhost:5432 usuario@IP_DEL_SERVIDOR -i /ruta/completa/a/tu/llave.pem
```

### Paso 2: Configurar tu Herramienta Local

Ya sea tu aplicación o un gestor de bases de datos (como DBeaver), debes configurarlo para que apunte a la entrada local del túnel.

**Parámetros de conexión:**
-   **Host:** `localhost`
-   **Puerto (Port):** `5433`  **(¡No el 5432!)**
-   **Usuario (User):** `miusuario` (o el que definiste en `docker-compose.yml`)
-   **Contraseña (Password):** `micontraseña`
-   **Nombre de la BD (Database):** `midabase`

**Ejemplo de Cadena de Conexión (Connection String):**
Este es el formato estándar URI usado por la mayoría de los frameworks.
```
postgresql://miusuario:micontraseña@localhost:5433/midabase
```

---
## Anexo A: Ejemplo de `docker-compose.yml` para PostgreSQL

Este es el archivo de configuración para levantar un servicio de PostgreSQL de forma declarativa.

### Código `docker-compose.yml`
```yaml
services:
  db:
    image: postgres:15
    container_name: postgres_db
    restart: always
    environment:
      - POSTGRES_USER=miusuario
      - POSTGRES_PASSWORD=micontraseña
      - POSTGRES_DB=midabase
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    deploy:
      resources:
        limits:
          memory: 2G

volumes:
  postgres_data:
    driver: local
```

### Cómo Utilizarlo

1.  En tu máquina local, crea una carpeta para tu proyecto.
2.  Dentro de esa carpeta, crea un archivo llamado `docker-compose.yml`.
3.  Pega el código de arriba en el archivo. **¡Asegúrate de cambiar el usuario y la contraseña por valores seguros!**
4.  Abre una terminal PowerShell y sigue los pasos 1-4 de la sección "Flujo de Trabajo para Gestionar Docker" para conectarte al servidor remoto.
5.  Navega con la terminal a la carpeta donde creaste el archivo (`cd C:\ruta\a\tu\proyecto`).
6.  Ejecuta el siguiente comando para iniciar el servicio:
    ```powershell
    # El comando se ejecuta localmente, pero gracias al túnel,
    # el contenedor se creará en el servidor remoto.
    docker compose up -d
    ```

### Desglose de la Configuración y Recomendaciones

- **`image: postgres:15`**
  - **Función:** Especifica la imagen a utilizar. `postgres` es la imagen oficial y `:15` es la versión.
  - **Recomendación:** Fija siempre una versión específica (ej. `:15`, `:15.3`) en lugar de usar `:latest`. Esto garantiza compilaciones predecibles y evita que actualizaciones automáticas rompan tu aplicación. Docker seleccionará automáticamente la versión de la imagen compatible con la arquitectura de tu servidor (aarch64).

- **`container_name: postgres_db`**
  - **Función:** Asigna un nombre fijo y legible al contenedor.
  - **Recomendación:** Es útil para referenciar el contenedor fácilmente en comandos directos (`docker logs postgres_db`), aunque no es estrictamente necesario si solo interactúas a través de Compose.

- **`restart: always`**
  - **Función:** Política de reinicio. `always` reiniciará el contenedor siempre que se detenga, a menos que sea detenido manualmente.
  - **Recomendación:** Para servicios críticos como una base de datos, usa `always` o `unless-stopped`. Esto asegura que el servicio se recupere automáticamente tras un reinicio del servidor o un fallo inesperado.

- **`environment:`**
  - **Función:** Establece variables de entorno dentro del contenedor, que PostgreSQL usa para su configuración inicial.
  - **Recomendación:** **¡Nunca subas credenciales a un repositorio de código (Git)!** Para producción, es mucho más seguro gestionar estos secretos usando un archivo `.env` al mismo nivel que tu `docker-compose.yml` o utilizando los sistemas de "secrets" de Docker.

- **`ports: - "5432:5432"`**
  - **Función:** Mapea un puerto del host (el primer valor) a un puerto del contenedor (el segundo). Esto hace que el puerto `5432` del contenedor sea accesible en el puerto `5432` del servidor.
  - **Recomendación:** Este mapeo es lo que permite que nuestro túnel SSH (`-L 5433:localhost:5432`) funcione. Si no necesitas acceso desde fuera del servidor (aparte de túneles), por seguridad podrías cambiarlo a ` "127.0.0.1:5432:5432" ` para que el puerto solo sea accesible desde el propio servidor.

- **`volumes: - postgres_data:/var/lib/postgresql/data`**
  - **Función:** Monta un "volumen nombrado" (`postgres_data`) en la ruta donde PostgreSQL almacena todos sus datos.
  - **Recomendación:** **Esta es la línea más importante para una base de datos.** Usar volúmenes asegura que los datos persistan incluso si el contenedor es eliminado y vuelto a crear. Los volúmenes nombrados son gestionados por Docker, son independientes de la estructura de carpetas del host y son la forma recomendada de manejar datos de estado.

- **`deploy: resources: limits: memory: 2G`**
  - **Función:** Establece un límite máximo de 2GB de RAM para este contenedor.
  - **Recomendación:** Siempre es una buena práctica establecer límites de recursos (memoria y CPU) para tus contenedores. Esto previene que un servicio con fugas de memoria o bajo alta carga consuma todos los recursos del servidor, garantizando la estabilidad del sistema.

- **`volumes: postgres_data:`**
  - **Función:** Declara el volumen nombrado a nivel raíz del archivo.
  - **Recomendación:** Esta es la sintaxis moderna y correcta. Permite a Docker gestionar el ciclo de vida del volumen.
