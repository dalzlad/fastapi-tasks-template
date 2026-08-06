# Tasks API (FastAPI + Neon Postgres)

Arquitectura simple en capas:

```
fastapi-tasks/
├── app/
│   ├── main.py          # crea la app y monta los routers
│   ├── config.py        # lee variables de entorno (.env)
│   ├── database.py      # engine, SessionLocal, Base, get_db()
│   ├── models.py        # modelos SQLAlchemy (tablas)
│   ├── schemas.py        # modelos Pydantic (validación in/out)
│   ├── crud.py           # funciones de acceso a datos
│   └── routers/
│       └── tasks.py   # endpoints /products
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

## 1. Crear y activar entorno virtual

```bash
python -m venv venv

# Linux / Mac
source venv/bin/activate

# Windows
venv\Scripts\activate
```

## 2. Instalar dependencias

```bash
pip install -r requirements.txt
```

## 3. Configurar la base de datos (Neon)

1. Crea un proyecto en https://neon.tech
2. Copia la "Connection string" que te da el dashboard.
3. Copia `.env.example` como `.env` y pega tu cadena en `DATABASE_URL`.

```bash
cp .env.example .env
```

`.env` ya está en `.gitignore`, así que tus credenciales nunca se suben al repo.

## 4. Ejecutar el servidor

```bash
uvicorn app.main:app --reload
```

La API queda en: http://127.0.0.1:8000

Documentación interactiva (Swagger): http://127.0.0.1:8000/docs

## Endpoints

| Método | Ruta                 | Descripción              |
|--------|----------------------|---------------------------|
| GET    | /tasks/           | Listar productos          |
| GET    | /tasks/{id}       | Obtener un producto        |
| POST   | /tasks/           | Crear un producto          |
| PATCH  | /tasks/{id}       | Actualizar (parcial)       |
| DELETE | /tasks/{id}       | Eliminar un producto       |

## Notas

- Las tablas se crean automáticamente al iniciar la app (`Base.metadata.create_all`).
  Para proyectos que crezcan, considera migrar a **Alembic** para manejar migraciones.
- Neon requiere `sslmode=require` en la cadena de conexión (ya viene en el `.env.example`).
