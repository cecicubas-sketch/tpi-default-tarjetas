# Backlog y sprints

El tablero se lleva en **GitHub Projects** (vista *Board*: Por hacer / En curso / Hecho). Cada tarea es un *issue* con responsable y etiqueta de etapa. Se trabajó en sprints cortos, con una revisión del grupo al cierre de cada uno.


## Sprint 1: Problema y datos (hasta el 24/11) Responsable: Eugenio Franco y Cecilia Raquel Cubas
- [x] Elegir el dataset y validar los requisitos de la consigna (objetivo, tamaño, licencia)
- [x] Redactar contexto, problema y propuesta
- [x] Diagrama de arquitectura de datos
- [x] Controles de calidad y lectura de los códigos sin documentar
- [x] Separar el lote de producción

## Sprint 2: Preparación y modelado (25/11 al 1/12) Responsable: Cecilia Raquel Cubas
- [x] Análisis exploratorio (univariado, bivariado, multivariado)
- [x] `preparacion.py`: limpieza, variables nuevas y pipeline con comprobaciones
- [x] Línea base (regla `PAY_0 ≥ 1`)
- [x] Búsqueda bayesiana de hiperparámetros (Random Forest y Boosting) registrada en MLflow
- [x] Comparación en validación cruzada y aporte de los grupos de variables

## Sprint 3: Selección, despliegue y monitoreo (2/12 al 6/12) Responsable: Sofía Carranza y Eugenio Franco
- [x] Umbral según la matriz de costos
- [x] Análisis de errores, calibración y atributos protegidos
- [x] Elección definitiva y comprobación en el hold-out con IC
- [x] Paquete MLflow con versión + `config_modelo.json`
- [x] `predecir_lote.py`, `app.py` y bitácora
- [x] Publicar la app en Streamlit Community Cloud
- [x] Monitoreo: evaluación en línea, desvíos, escenario simulado, criterio de reentrenamiento
- [x] Interpretación: permutación, SHAP y tres casos individuales

## Sprint 4: Entrega y exposición (7/12 al 9/12) 
- [x] Informe (hasta 15 páginas). Responsable: Sofía Carranza
- [ ] Presentación 9/12. Responsables: Sofía Carranza, Cecilia Raquel Cubas y Eugenio Franco
- [ ] README y requirements finales; revisar que el repositorio corra desde cero
- [ ] Ensayo de la exposición (mínimo 3 minutos por integrante, con la app funcionando)
- [x] Entrega en el campus: 8/12 · Responsable: Sofía Carranza
