# Backlog y sprints

El tablero se lleva en **GitHub Projects** (vista *Board*: Por hacer / En curso / Hecho). Cada tarea es un *issue* con responsable y etiqueta de etapa. Se trabajó en sprints cortos, con una revisión del grupo al cierre de cada uno.

> Completar el responsable de cada tarea y ajustar las fechas a lo que realmente se hizo.

## Sprint 1: Problema y datos (hasta el 24/11)
- [x] Elegir el dataset y validar los requisitos de la consigna (objetivo, tamaño, licencia)
- [x] Redactar contexto, problema y propuesta
- [x] Diagrama de arquitectura de datos
- [x] Controles de calidad y lectura de los códigos sin documentar
- [x] Separar el lote de producción

## Sprint 2: Preparación y modelado (25/11 al 1/12)
- [x] Análisis exploratorio (univariado, bivariado, multivariado)
- [x] `preparacion.py`: limpieza, variables nuevas y pipeline con comprobaciones
- [x] Línea base (regla `PAY_0 ≥ 1`)
- [x] Búsqueda bayesiana de hiperparámetros (Random Forest y Boosting) registrada en MLflow
- [x] Comparación en validación cruzada y aporte de los grupos de variables

## Sprint 3: Selección, despliegue y monitoreo (2/12 al 6/12)
- [ ] Umbral según la matriz de costos
- [ ] Análisis de errores, calibración y atributos protegidos
- [ ] Elección definitiva y comprobación en el hold-out con IC
- [ ] Paquete MLflow con versión + `config_modelo.json`
- [ ] `predecir_lote.py`, `app.py` y bitácora
- [ ] Publicar la app en Streamlit Community Cloud
- [ ] Monitoreo: evaluación en línea, desvíos, escenario simulado, criterio de reentrenamiento
- [ ] Interpretación: permutación, SHAP y tres casos individuales

## Sprint 4: Entrega y exposición (7/12 al 9/12)
- [ ] Completar las lecturas marcadas con ✍️ en el notebook
- [ ] README y requirements finales; revisar que el repositorio corra desde cero
- [ ] Informe (hasta 15 páginas) y presentación
- [ ] Ensayo de la exposición (mínimo 3 minutos por integrante, con la app funcionando)
- [ ] Entrega en el campus: 8/12 · Exposición: 9/12
