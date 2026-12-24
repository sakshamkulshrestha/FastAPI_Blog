# fastapi blog

a blog backend built with fastapi and python 3.14, featuring rest api endpoints and server-rendered pages using jinja2. managed with `uv` for dependency management.

## setup

```bash
git clone https://github.com/sakshamkulshrestha/FastAPI_Blog
cd FastAPI_Blog
uv sync
uv run fastapi dev main.py
```

run all commands from the project root to ensure the `templates/` and `static/` directories are resolved correctly.

## endpoints

| method | path | output |
|---|---|---|
| `GET` | `/` and `/posts` | html blog pages |
| `GET` | `/api/posts` | json post list |
| `GET` | `/docs` | swagger ui |

## project structure

- `main.py` — fastapi application and route definitions
- `templates/` — jinja2 templates (`layout.html` and `home.html`)
- `static/` — css, javascript, icons, and images
- `pyproject.toml` / `uv.lock` — project dependencies and lockfile