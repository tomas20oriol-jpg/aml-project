# aml-project

## Estructura

```
data/raw/         datos originales (no se suben a git)
data/processed/   datos limpios / features
notebooks/        exploración y análisis
src/aml_project/  código reutilizable
models/           modelos entrenados
reports/figures/  gráficos para la memoria
docs/             enunciado y documentación
tests/            tests
```

## Entorno

```bash
poetry install
poetry run python -m ipykernel install --user --name aml-project --display-name "Python (aml-project)"
```

Abrir en VS Code desde WSL: `code ~/aml-project`.
