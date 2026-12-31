# AGENTS.md Legacy Pay

## Comandos

- Instalar: `uv sync --all-groups`
- Probar: `uv run --frozen pytest -q --cov=app --cov-report=term-missing`.
- Revisar estilos: `uv run --frozen ruff check .`.
- Revisar tipos: `uv run --frozen mypy app/ --ignore-missing-imports`.

## Reglas

- No mostrar, editar ni acceder a variables de entorno del archivo `.env`.
- No agregar dependencias extras sin previa autorización.
- Representar montos de dinero siempre en `Decimal`, nunca usar `Float`.

## Donde está cada cosa

- API: `app/main.py` (FastAPI + Pydantic)
- Spec de reembolsos: [A PLANIFICAR]
- Decisiones de arquitectura: [A PLANIFICAR]
- Tests ; `tests/`
