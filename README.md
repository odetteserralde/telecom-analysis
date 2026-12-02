# Análisis de una empresa de telecomunicaciones – Sprint 7

Este repositorio contiene el análisis realizado durante el Sprint 7 de ConnectaTel, empresa de telecomunicaciones en Colombia y México.

**Datasets:**
plans.csv: los planes actuales (precio, minutos incluidos, GB incluidos, costo por extra).
users_latam.csv: información de clientes: edad, ciudad, fecha de registro, plan contratado.
usage.csv: el detalle de uso real: llamadas (duración) y mensajes (longitud).

plans (2 filas, 8 columnas)
users (4000 filas, 8 columnas)
usage (40000 filas, 6 columnas)
con valores faltantes, sentinels, outliers y problemas de calidad

## 📂 Contenido del repositorio

- `[notebooks/S7 Version-Estudiante-Project-ConnectaTel.ipynb]`
  → Notebook principal con limpieza, distribuciones, outliers y conclusiones.
  
## ▶ Cómo abrir el notebook en Google Colab

Haz clic en el siguiente botón:

[![Open In Colab]([https://colab.research.google.com/assets/colab-badge.svg](https://colab.research.google.com/github/odetteserralde/telecom-analysis/blob/main/S7_Version_Estudiante_Project_ConnectaTel.ipynb))]([URL_DEL_NOTEBOOK_EN_GITHUB](https://github.com/odetteserralde/telecom-analysis/blob/main/S7_Version_Estudiante_Project_ConnectaTel.ipynb))

O:

1. Abre el archivo `.ipynb` en GitHub
2. Haz clic en **Open in Colab**

## 📘 Cómo reproducir el análisis

1. Abre `notebooks/S7 Version-Estudiante-Project-ConnectaTel.ipynb`
2. Ejecuta las celdas en orden
3. El notebook carga automáticamente el dataset desde `/datasets/` o desde un enlace público (según corresponda)

## 🧠 Objetivo del análisis

- Identificar patrones de consumo de llamadas y mensajes.
- Analizar diferencias de comportamiento entre segmentos de clientes.
- Detectar valores atípicos e inconsistencias en los registros.
- Explorar la relación entre edad, tipo de plan y nivel de consumo.
