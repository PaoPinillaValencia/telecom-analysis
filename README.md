# Análisis de clientes ConnectaTel

## Objetivo del proyecto
Analizar el comportamiento de uso de los clientes de ConnectaTel, empresa de telecomunicaciones con operaciones en México y Colombia, para identificar patrones de uso de llamadas y mensajes, detectar comportamientos atípicos y crear segmentos de clientes que permitan optimizar la oferta de planes.

## Datasets utilizados
- **plans.csv:** planes actuales (precio, minutos, mensajes y GB incluidos, costo por extra).
- **users_latam.csv:** información de los clientes (edad, ciudad, fecha de registro, plan y fecha de cancelación).
- **usage.csv:** detalle del uso real (llamadas con su duración y mensajes con su longitud) durante 2024.

## Etapas del análisis
1. **Carga y exploración** de los tres datasets.
2. **Identificación de problemas de calidad:** valores nulos, sentinelas (-999 en edad, "?" en ciudad) y fechas fuera de rango.
3. **Limpieza básica:** reemplazo de sentinelas, corrección de fechas imposibles y verificación de nulos MAR.
4. **Resumen estadístico por usuario:** total de mensajes, llamadas y minutos por cliente.
5. **Visualización y outliers:** histogramas, boxplots y método IQR.
6. **Segmentación de clientes** por nivel de uso y por edad.
7. **Insight ejecutivo** con conclusiones y recomendaciones para el negocio.

## Herramientas
Python, pandas, numpy, matplotlib y seaborn.

## Cómo ejecutar el notebook
1. Abre [Google Colab](https://colab.research.google.com/).
2. Ve a **File → Open notebook → GitHub** y pega el link de este repositorio.
3. Selecciona el archivo `.ipynb` del proyecto.

## Guía de reproducción
1. Descarga los tres archivos CSV (`plans.csv`, `users_latam.csv`, `usage.csv`).
2. Súbelos a Colab (ícono de carpeta 📁 a la izquierda → *Upload*).
3. En la primera celda de carga, cambia las rutas `/datasets/...` por la ubicación de tus archivos (por ejemplo, `plans.csv`).
4. Ejecuta todas las celdas en orden con **Runtime → Run all**.
