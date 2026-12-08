# TPI 2026 — Moroso o cumplidor: default de clientes de tarjeta de crédito

Trabajo Práctico Integrador de **Implementación de modelos de aprendizaje automático** (Maestría en Métodos Cuantitativos para la Gestión y Análisis de Datos en Organizaciones).

El modelo estima, al cierre de cada mes, la probabilidad de que un cliente **no pague el resumen del mes siguiente**. Con esa probabilidad, el área de cobranzas decide a quién contactar primero y a quién pausarle créditos nuevos.

## Datos

*Default of Credit Card Clients* (Yeh, 2009), UCI Machine Learning Repository, licencia CC BY 4.0. Son 30.000 clientes de Taiwán, de abril a septiembre de 2005.

- Kaggle: <https://www.kaggle.com/datasets/uciml/default-of-credit-card-clients-dataset>
- El notebook busca `UCI_Credit_Card.csv` en la carpeta de trabajo o en `data/credit/`. Si no lo encuentra, lo descarga con `kagglehub`.

## Estructura del repositorio

| Archivo / carpeta | Qué es |
|---|---|
| `TPII_Default_Tarjetas.ipynb` | Notebook de desarrollo: problema, preparación, modelado, despliegue, monitoreo e interpretación |
| `preparacion.py` | Limpieza, variables nuevas y transformaciones. Se usa igual en entrenamiento y en producción |
| `modelo/` | Modelo empaquetado con MLflow (pipeline completo + firma + dependencias) |
| `config_modelo.json` | Versión, umbral, métricas del hold-out con IC 95 %, rangos de entrenamiento |
| `predecir_lote.py` | Despliegue por lotes: CSV de clientes → CSV de predicciones |
| `app.py` | App web (Streamlit): un cliente o un lote |
| `bitacora.py` | Registro de cada predicción |
| `bitacora/` | Bitácoras generadas (`bitacora_lotes.csv`, `bitacora_app.csv`) |
| `predicciones_produccion.csv` | Predicciones del lote de producción (entregable del despliegue por lotes) |
| `requirements.txt` | Librerías con las versiones usadas en el entrenamiento |
| `BACKLOG.md` | Sprints y tareas (espejo del tablero de GitHub Projects) |

## Cómo ejecutar cada parte

### 1. Entrenar y evaluar (notebook)

Abrir `TPII_Default_Tarjetas.ipynb` en Google Colab y ejecutar todas las celdas. Con `USAR_DRIVE = True`, los archivos quedan en `Mi unidad/TPII_Default_Tarjetas`. La búsqueda de hiperparámetros tarda unos 20 minutos. El notebook genera `preparacion.py`, `modelo/`, `config_modelo.json`, `bitacora.py`, `predecir_lote.py`, `app.py`, `requirements.txt` y las predicciones del lote de producción.

### 2. Predicción por lotes

```bash
pip install -r requirements.txt
python predecir_lote.py --entrada clientes.csv --salida predicciones.csv
```

El CSV de entrada necesita las columnas del dataset original (`ID`, `LIMIT_BAL`, `SEX`, ..., `PAY_AMT6`), sin el objetivo. La salida tiene `ID`, `probabilidad_moroso`, `clase`, `orden_contacto` y `version_modelo`. Cada predicción se agrega a `bitacora/bitacora_lotes.csv`.

### 3. App web

**App publicada:** <https://tpii-default-tarjetas.streamlit.app/>
Local:
```bash
streamlit run app.py
```

Publicación en Streamlit Community Cloud:
1. Subir a este repositorio `app.py`, `bitacora.py`, `preparacion.py`, `config_modelo.json`, `requirements.txt` y la carpeta `modelo/`.
2. En <https://share.streamlit.io>, elegir *Create app* → *Deploy a public app from GitHub*. Indicar el repositorio, la rama `main` y el archivo `app.py`.
3. En *Advanced settings*, elegir la **misma versión de Python** que se usó para entrenar (la imprime el notebook en la Parte 4).

> En Streamlit Community Cloud el disco no es permanente: la bitácora de la app se puede descargar desde la barra lateral, pero se pierde si la app se reinicia.

### 4. Monitoreo

Está en la Parte 5 del notebook. Pasa el lote de producción por `predecir_lote.py`, compara el desempeño con el intervalo de confianza del hold-out, mide desvíos (KS, PSI, KL, clasificador de dominio) y aplica el criterio de reentrenamiento.

## Bitácora

Una fila por predicción, con los campos `fecha_hora`, `version_modelo`, `modo` (lote o individual), `id_lote`, `id_cliente`, `resumen_entrada` (límite, edad, `PAY_0`, saldo y pago de septiembre, en JSON), `n_faltantes`, `n_fuera_de_rango` (variables fuera del rango de entrenamiento), `probabilidad`, `clase` y `tiempo_ms`. En modo lote, `tiempo_ms` es el tiempo del lote dividido por la cantidad de casos.

## Versionado del modelo

`MAYOR.MENOR.PARCHE`: se cambia el MENOR al reentrenar con datos nuevos y el MAYOR al cambiar variables o algoritmo. La versión queda en `config_modelo.json`, en los metadatos del paquete MLflow y en cada fila de la bitácora.
