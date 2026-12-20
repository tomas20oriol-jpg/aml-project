# aml-project

Detección de blanqueo de dinero con machine learning, usando SAML-D: 9,5 millones de transacciones simuladas, de las que solo el 0,1% son blanqueo.

## Resultados

Resultados en el test (julio y agosto de 2023), con el umbral de 0,5:

| Modelo | PR-AUC | Blanqueo detectado | Alertas correctas |
|---|---|---|---|
| Decision Tree (baseline) | 0,072 | 86% | 1,1% |
| Random Forest | 0,317 | 88% | 1,2% |
| **XGBoost** | **0,706** | 52% | 96% |
| XGBoost + SMOTE | 0,528 | 48% | 69% |

Con el umbral elegido en mayo y junio (0,055), XGBoost detecta el 70% del blanqueo y el 52% de sus alertas son correctas. Los datos son simulados, así que en un banco real lo esperable sería un resultado más bajo.

## Notebooks

Se ejecutan en este orden, con los datos originales en `data/raw/SAML-D.csv`:

1. `00_eda`: exploración de los datos
2. `01_preprocessing`: limpieza y transformación del importe
3. `02_feature_engineering`: actividad de las cuentas y separación en train y test
4. `03_baseline_model`: árbol de decisión, el modelo de referencia
5. `04_random_forest`: Random Forest
6. `05_xgboost`: XGBoost, prueba con SMOTE y elección del umbral

## Estructura

```
data/raw/         datos originales (no se suben a git)
data/processed/   datos limpios / features
notebooks/        exploración y análisis
src/aml_project/  código reutilizable
models/           modelos entrenados
reports/          resultados de los modelos
reports/figures/  gráficos para la memoria
tests/            tests
```

## Entorno

```bash
poetry install
poetry run python -m ipykernel install --user --name aml-project --display-name "Python (aml-project)"
```

Abrir la carpeta en VS Code y elegir el kernel del entorno `.venv`. Los notebooks usan rutas relativas a la raíz del proyecto.
