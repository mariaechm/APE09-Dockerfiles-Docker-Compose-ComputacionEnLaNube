# APE 09 – DataAliment en contenedores (Dockerfile multi-stage + Docker Compose)

**Asignatura:** Computación en la Nube – Universidad Nacional de Loja

**Estudiante:** María Elizabeth Chuico Medina

**Guía:** APE N.° 9 – Construcción de Dockerfiles y composición de microservicios con Docker Compose

DataAliment es el sistema del Proyecto ABP para registrar lo que una persona come en el día y ver sus calorías y macronutrientes. Está hecho con **Java 21, Spring Boot, Vaadin y MySQL**. En este repositorio se empaqueta en una imagen Docker multi-stage y se ejecuta junto a su base de datos con Docker Compose.

## Contenido

| Archivo | Para qué sirve |
| --- | --- |
| `Dockerfile` | Imagen **multi-stage**: compila con JDK 21 y ejecuta solo con JRE 21 Alpine |
| `Dockerfile.single` | Imagen de **una sola etapa**, solo para comparar el tamaño |
| `docker-compose.yml` | Servicios `app` y `db`, red `backend` y volumen `mysql-datos` |
| `.env.example` | Plantilla de variables de entorno (credenciales) |
| `.dockerignore` | Archivos que no se envían al contexto de construcción |
| `datos/alimentos.sql` | Catálogo inicial de 43 alimentos (USDA FoodData Central) |
| `datos/consumos_demo.sql` | Consumos de demostración para una cuenta de cliente |

## Requisitos

- Docker Desktop (Windows o macOS) o Docker Engine con el plugin Compose (Linux).
- Conexión a Internet la primera vez: se descargan las imágenes base, las dependencias de Maven y las de Vaadin.

## Ejecutar

```bash
git clone <URL-de-este-repositorio>
cd APE09_Docker_Chuico_Maria

# 1. Crear el archivo de variables y cambiar las contraseñas
cp .env.example .env            # En PowerShell: Copy-Item .env.example .env

# 2. Construir la imagen y levantar los dos servicios
docker compose up -d --build

# 3. Ver el estado (la base debe quedar "healthy" antes de que arranque la app)
docker compose ps
```

La aplicación queda en **http://localhost:8080** y `http://localhost:8080/salud` responde `OK`.

> **Si el puerto 8080 está ocupado** (error *"Ports are not available"* o *"Intento de acceso a un socket no permitido"*), cambie `APP_PORT` en el `.env`, por ejemplo `APP_PORT=8081`, y ejecute de nuevo `docker compose up -d`. La aplicación quedará en http://localhost:8081.
>
> **Si la aplicación se reinicia con "Access denied for user"**, las contraseñas del `.env` se cambiaron después del primer arranque. MySQL solo las aplica con el volumen vacío: ejecute `docker compose down -v` y luego `docker compose up -d` (esto borra los datos de la base).

La primera construcción tarda varios minutos; las siguientes usan la caché.

### Cargar el catálogo de alimentos

Con la aplicación ya iniciada (Hibernate crea las tablas al arrancar):

```bash
docker compose exec -T db sh -c 'mysql -u"$MYSQL_USER" -p"$MYSQL_PASSWORD" "$MYSQL_DATABASE"' < datos/alimentos.sql
```

En PowerShell:

```powershell
Get-Content datos/alimentos.sql | docker compose exec -T db sh -c 'mysql -u"$MYSQL_USER" -p"$MYSQL_PASSWORD" "$MYSQL_DATABASE"'
```

## Variables de entorno

| Variable (`.env`) | Uso |
| --- | --- |
| `MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD` | Base de datos y usuario que crea MySQL y que usa la aplicación |
| `MYSQL_ROOT_PASSWORD` | Contraseña de root de MySQL |
| `ADMIN_EMAIL`, `ADMIN_PASSWORD` | Primer administrador (solo si la base no tiene ninguno) |
| `APP_PORT` | Puerto publicado en el equipo (8080 por defecto) |

Dentro de la imagen se definen además `PORT=8080`, `TZ=America/Guayaquil` y `JAVA_TOOL_OPTIONS=-XX:MaxRAMPercentage=75`.
El archivo `.env` está en `.gitignore`: las contraseñas no se suben al repositorio.

## `ENTRYPOINT` frente a `CMD`

```dockerfile
ENTRYPOINT ["java", "-jar", "/app/app.jar"]     # programa que siempre se ejecuta
CMD ["--spring.profiles.active=prod"]           # argumentos por defecto
```

- `ENTRYPOINT` fija el ejecutable del contenedor. Solo se cambia con `docker run --entrypoint`.
- `CMD` da los argumentos por defecto. Se reemplazan escribiendo otros al final de `docker run`:

```bash
# Con el CMD por defecto: en los logs aparece "The following 1 profile is active: \"prod\""
docker compose logs app | grep -i "profile is active"

# Reemplazando el CMD: se ejecuta una copia de app con otro argumento
docker compose run --rm app --spring.profiles.active=demo
#   -> en los logs aparece: The following 1 profile is active: "demo"   (Ctrl+C para salir)

# Reemplazando el ENTRYPOINT: en vez de Java se abre un comando de la imagen
docker run --rm --entrypoint sh dataaliment:multistage -c "whoami; ls -lh /app"
```

## Puertos, logs y comandos dentro del contenedor

```bash
docker compose ps                                   # puertos publicados
docker compose logs -f app                          # logs de la aplicación (Ctrl+C para salir)
docker compose logs db                              # logs de MySQL
docker compose exec app sh -c "whoami; java -version; env | grep -E 'MYSQLHOST|PORT|TZ'"
docker compose exec db sh -c 'mysql -u"$MYSQL_USER" -p"$MYSQL_PASSWORD" "$MYSQL_DATABASE" -e "SHOW TABLES;"'
docker network inspect dataaliment-backend          # contenedores conectados a la red
docker volume inspect dataaliment-mysql-datos       # dónde se guardan los datos
```

La base **no publica** su puerto 3306: solo la aplicación la alcanza por la red `backend`, usando el nombre de servicio `db`.

## Medir el tamaño de la imagen (antes y después de multi-stage)

```bash
# Antes: una sola etapa
docker build -f Dockerfile.single -t dataaliment:single .
# Después: multi-stage (también la construye docker compose)
docker build -t dataaliment:multistage .

docker images dataaliment
docker history dataaliment:multistage
```

## Persistencia

```bash
docker compose down        # elimina los contenedores, el volumen se conserva
docker compose up -d       # los datos siguen ahí
docker compose down -v     # elimina también el volumen (se pierden los datos)
```

## Créditos

Aplicación DataAliment desarrollada de un ciclo anterior por el equipo de un compañero (repositorio original: https://github.com/Jasiel2023/sistemadiarioalimentacion). En este repositorio se añadieron el `Dockerfile` multi-stage, el `Dockerfile.single`, el `docker-compose.yml` con red y volumen, el `.env.example`, el `.dockerignore` y este `README.md`. Los archivos Docker originales del equipo están en `docs/`.
