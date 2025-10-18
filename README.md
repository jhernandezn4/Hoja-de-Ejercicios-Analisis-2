# Docker Lab - Flask + PostgreSQL

## 🚀 Instrucciones de uso

### 1️⃣ Construir y ejecutar los servicios
```bash
docker compose up -d
```

### 2️⃣ Verificar contenedores
```bash
docker ps
```

### 3️⃣ Probar la aplicación
```bash
# Verificar conexión con la base de datos
curl http://localhost:8080

# Agregar un nuevo mensaje
curl -X POST "http://localhost:8080/add?texto=HolaDocker"

# Listar mensajes
curl http://localhost:8080/list
```

### 4️⃣ Detener contenedores y verificar persistencia
```bash
docker compose down
docker compose up -d
curl http://localhost:8080/list
```

## 🐛 Bugs corregidos

1. **app.py**: Faltaba el código para ejecutar Flask (`app.run()`)
2. **requirements.txt**: `psycopg2` cambiado a `psycopg2-binary` para evitar problemas de compilación en contenedores
