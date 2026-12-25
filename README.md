# Análisis ConnectaTel — Segmentación, Uso y Retención de Clientes

## Objetivo del proyecto
Analizar el comportamiento de los clientes de **ConnectaTel** a partir de sus planes, datos demográficos y registros de uso para diagnosticar la calidad de los datos, identificar segmentos por edad y nivel de consumo, evaluar valores atípicos (*outliers*) y entregar recomendaciones accionables de retención y *upselling* (enfoque en la transición entre **Basico** y **Premium**).

## Datasets utilizados
* `plans.csv`: catálogo de planes comerciales (`Basico` y `Premium`), tarifas mensuales, minutos, mensajes y datos incluidos.
* `users_latam.csv`: base de **4,000 usuarios** con información demográfica, plan contratado, fecha de registro (`reg_date`) y fecha de baja (`churn_date`).
* `usage.csv`: **40,000 registros de uso** (llamadas y mensajes de texto) con fechas, duraciones (`duration`) y longitudes (`length`).

## Etapas del análisis realizadas
1. **Exploración y diagnóstico (incluyendo 2.2):** revisión de estructura, nulos estructurales vs. errores de captura, valores centinela (`-999` en `age`, `"?"` en `city`), fechas futuras en `reg_date` y cruces entre `type` y las métricas de `usage`.
2. **Limpieza y preparación:** imputación de `age` con la mediana válida, normalización de `city` a valores faltantes, tratamiento de fechas inválidas y agregación de actividad por `user_id` (`cant_mensajes`, `cant_llamadas`, `cant_minutos_llamada`).
3. **Análisis visual y estadístico (5.1 y 5.2):** histogramas e *boxplots* por plan, cálculo de IQR y decisión fundamentada de conservar los *outliers* superiores (priorizando medianas y análisis de sesgo).
4. **Segmentación (6):** clasificación de clientes mediante funciones (`def`) y reglas condicionales (`if`/`elif`/`else`) en grupos de edad (`Joven`, `Adulto`, `Adulto Mayor`) y nivel de uso (`Bajo uso`, `Uso medio`, `Alto uso`), con conteos anotados en gráficos.
5. **Síntesis ejecutiva (7 / 8.1):** traducción de hallazgos a decisiones de negocio sobre rotación (*churn*), concentración de *heavy users* en `Basico` y oportunidades de oferta.

## Cómo ejecutar el notebook

### En Google Colab
1. Sube el notebook (`.ipynb`) y los archivos `plans.csv`, `users_latam.csv` y `usage.csv` a tu espacio de trabajo (o monta Google Drive).
2. Abre el cuaderno en **Google Colab** (`Archivo` → `Subir notebook` o desde GitHub).
3. Verifica que las rutas de `pd.read_csv(...)` apunten a la carpeta donde quedaron los CSV.
4. Ejecuta las celdas en orden (`Entorno de ejecución` → `Ejecutar todas`).

### En local (Jupyter / VS Code)
```bash
git clone <https://github.com/pedroluisttx/sprint7-final-project>
cd <sprint7-final-project>
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook
