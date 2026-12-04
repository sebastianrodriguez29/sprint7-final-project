# sprint7-final-project
# ConnectaTel – Análisis de Segmentación de Clientes (LATAM)

Este repositorio contiene el análisis realizado para ConnectaTel sobre el comportamiento de uso de sus clientes en Latinoamérica. El proyecto cruza tres fuentes (planes, clientes y uso) para identificar segmentos, detectar problemas de calidad de datos y proponer acciones para mejorar la oferta de planes.

## 📂 Contenido del repositorio

- `notebooks/S7 Version-Estudiante-Project-ConnectaTel.ipynb`
  → Notebook principal con carga de datos, limpieza, EDA, distribuciones, outliers, segmentación y conclusiones.
- `data/`
  → Archivos fuente: `plans.csv`, `users_latam.csv` y `usage.csv`.

## ▶ Abrir el notebook en Google Colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1k9TgF4ErIhBup2gxu-I_m7t9a-cFD84O?usp=sharing)

O bien, abre directamente el enlace: https://colab.research.google.com/drive/1k9TgF4ErIhBup2gxu-I_m7t9a-cFD84O?usp=sharing

## 📊 Datasets

| Archivo | Registros | Descripción |
|---|---|---|
| `plans.csv` | — | Catálogo de planes (Básico y Premium). |
| `users_latam.csv` | 4,000 | Clientes con edad, ciudad, plan y fecha de registro. |
| `usage.csv` | 40,000 | Eventos de uso por cliente: llamadas (`call`) y mensajes (`text`). |

## ⚠️ Problemas de calidad detectados

- **`age`:** 50 registros con el valor centinela `-999`, reemplazados por la mediana.
- **`city`:** 469 nulos y 96 valores `"?"`, unificados como `"Desconocida"`.
- **`reg_date`:** 40 registros de 2026, año que no encaja con el resto del registro (2022 a 2024).
- **`duration` y `length`:** 55% y 45% de nulos. Son faltantes estructurales: `duration` solo existe en llamadas y `length` solo en mensajes.
- **`date`:** 50 nulos (0.125%), sin impacto relevante.

## 🧠 Objetivo del análisis

- Identificar problemas de calidad de datos y documentarlos.
- Construir un pipeline de limpieza reproducible.
- Analizar la distribución de edad, mensajes, llamadas y minutos por cliente.
- Identificar outliers de uso y decidir su tratamiento.
- Segmentar clientes por nivel de uso y edad, y generar recomendaciones de planes para el equipo de Estrategia de ConnectaTel.

## 🔍 Principales hallazgos

- El uso está concentrado: la mayoría de los clientes tiene bajo o medio consumo, y un grupo pequeño de alto uso genera gran parte de la actividad.
- La edad no separa comportamientos de uso con claridad; la distribución es prácticamente uniforme entre 18 y 80 años.
- El plan Básico concentra el 64.9% de los clientes.
- Los outliers de uso (mensajes, llamadas y minutos) son plausibles y se conservan; para promedios sensibles, se usa una versión winsorizada con los límites IQR.

## ▶ Cómo reproducir el análisis

1. Abre el notebook desde el enlace de Colab o desde `notebooks/S7 Version-Estudiante-Project-ConnectaTel.ipynb` en Jupyter.
2. Ejecuta las celdas en orden, de arriba hacia abajo (o usa *Restart & Run All*).
3. El notebook carga los datos desde `/datasets/` (o desde `data/` si se clona el repositorio). Ajusta la ruta si es necesario.

## 🛠 Requisitos

- Python 3.9+
- pandas, numpy, matplotlib, seaborn

```bash
pip install pandas numpy matplotlib seaborn
```

## 📌 Notas

- Los segmentos de uso (`grupo_uso`) y de edad (`grupo_edad`) se definen con reglas fijas de negocio; cambiar los umbrales modifica los resultados.
- Los valores de `duration` y `length` no se imputan: el análisis se hace dentro de cada tipo de registro.

---

**Commit:** `feat: add final ConnectaTel analysis`
