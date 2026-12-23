# Primeros pasos con pandas — Checkpoint 4

**Alumno:** Ian Zaid (PanTostado09)
**Materia:** Ciencia de datos — Hybridge Education
**Checkpoint 4:** Conoce pandas

Repositorio de trabajo a partir de la plantilla de la materia
(`mendiolaleonel2002-debug/pandas`), con el notebook ejecutado, verificado
y completado con análisis propio.

## Contenido

- `primeros_pasos_con_pandas.ipynb` — Notebook con:
  - Series y DataFrames desde diccionarios (ejemplo de stock de frutas).
  - Carga e inspección del dataset de IMDB (`data/imdb.csv`, 1000 películas)
    con `read_csv`, `head`, `tail`, `columns` e `info`.
  - Limpieza: renombrado de `Revenue (Millions)` a `Revenue_Millions`,
    detección de nulos con `isna` y eliminación con `dropna`
    (quedan 838 registros completos).
  - Estadísticas con `describe`, calificación promedio y valores únicos.
  - Filtrado booleano (películas con rating mayor a 8) y `value_counts`.
  - Visualizaciones con Seaborn: barras, histograma, scatter, KDE, violín
    y mapa de calor de correlaciones.
  - Análisis propio: top 5 películas por calificación (encabeza
    *The Dark Knight*, 9.0), correlación calificación vs ingresos de 0.217
    (débil: mejor calificación no garantiza ganar más) e ingreso promedio
    por año.
- `data/imdb.csv` — Dataset de las 1000 películas más populares de IMDB.

## Cómo ejecutarlo

```bash
pip install -r requirements.txt
jupyter notebook primeros_pasos_con_pandas.ipynb
```

Ejecuta las celdas en orden, de arriba hacia abajo. Todas las salidas y
gráficas ya están incrustadas en el notebook como evidencia.
