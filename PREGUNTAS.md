# Reflexión Final - Docker Compose: Flask + PostgreSQL

## 1. ¿Por qué es mejor usar variables de entorno que hardcodear credenciales?

Básicamente, hardcodear las credenciales en el código es mala idea porque quedan expuestas en tu repositorio de Git. Cualquiera que tenga acceso puede verlas, lo cual es un riesgo de seguridad enorme.

Las variables de entorno te dan flexibilidad para cambiar las configuraciones sin tocar el código. Puedes usar diferentes credenciales para desarrollo, pruebas y producción fácilmente. Además, si necesitas cambiar una contraseña comprometida, solo actualizas la variable sin recompilar nada.

En resumen: el código se enfoca en la lógica y la configuración queda separada, que es como debe ser.

**Ejemplo:**
```python
host=os.getenv("DB_HOST")        # Correcto
# vs
host="postgres-db"               # Mal
```

---

## 2. ¿Qué ventaja ofrece Docker Compose frente a ejecutar contenedores por separado?

La diferencia es brutal. Sin Docker Compose tendrías que ejecutar un montón de comandos para crear redes, volúmenes, construir imágenes y levantar cada contenedor por separado. Con Docker Compose solo haces `docker compose up -d` y listo, todo arriba.

Además, Docker Compose maneja automáticamente el networking entre contenedores (se comunican por nombre sin configurar nada) y el orden de inicio con `depends_on`. Si PostgreSQL no está listo, Flask espera.

Todo queda documentado en un archivo YAML que cualquiera puede leer y replicar el entorno exacto en su máquina. Es más fácil de mantener y escalar.

**Comparación:**

```bash
# Sin Docker Compose (múltiples comandos complicados)
docker network create mi-red
docker volume create db_data
docker run -d --name postgres-db --network mi-red -e POSTGRES_DB=mensajesdb ...
docker build -t flask-app .
docker run -d --name flask-app --network mi-red -p 8081:5000 ...

# Con Docker Compose (simple)
docker compose up -d
```

---

## 3. ¿Qué sucede si eliminas el volumen `db_data`?

Simple: pierdes todos los datos para siempre. Si borras el volumen, todos los mensajes guardados en PostgreSQL se van.

El volumen es lo que hace que los datos persistan aunque elimines y recrees los contenedores. Sin él, cada vez que hagas `docker compose down` perderías todo. Con el volumen, los datos sobreviven en tu disco incluso si el contenedor desaparece.

Cuando vuelvas a levantar los contenedores después de borrar el volumen, PostgreSQL arrancará desde cero con una base de datos vacía. La tabla `mensajes` se volverá a crear automáticamente (por el `CREATE TABLE IF NOT EXISTS` en el código), pero sin datos anteriores.

**Comandos útiles:**

```bash
# Detener contenedores pero mantener los datos
docker compose down

# Detener contenedores Y borrar datos (cuidado!)
docker compose down -v

# Ver qué volúmenes existen
docker volume ls

# Borrar un volumen específico
docker volume rm hoja_db_data
```

**Prueba rápida:**

```bash
# Agrega un mensaje
curl -X POST "http://localhost:8081/add?texto=PruebaPersistencia"

# Para y reinicia (sin -v)
docker compose down
docker compose up -d

# El mensaje sigue ahí
curl http://localhost:8081/list

# Ahora para y borra volumen
docker compose down -v
docker compose up -d

# El mensaje ya no existe
curl http://localhost:8081/list
```

---

**Fecha:** 18 de octubre de 2025  
**Proyecto:** Docker Compose - Flask + PostgreSQL
