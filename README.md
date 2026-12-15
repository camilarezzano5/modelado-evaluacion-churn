# Modelado y Evaluación de Clasificación - Churn

## Descripción del proyecto

Este proyecto desarrolla un modelo de Machine Learning para predecir el abandono de clientes (Churn) de una empresa de telecomunicaciones.

Se utiliza el conjunto de datos IBM Telco Customer Churn, con información de clientes, servicios contratados y características de facturación.

## Tecnologías utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Desarrollo

1. Carga y exploración del conjunto de datos.
2. Limpieza y preparación de variables.
3. División de datos en entrenamiento (80%) y prueba (20%).
4. Entrenamiento de un modelo de Regresión Logística.
5. Evaluación mediante Accuracy, Precision, Recall y F1-score.
6. Visualización de la matriz de confusión.

## Resultados obtenidos

| Métrica | Resultado |
|---|---:|
| Accuracy | 80,38% |
| Precision | 64,85% |
| Recall | 57,22% |
| F1-score | 60,80% |

## Matriz de confusión

- Verdaderos negativos: 917
- Falsos positivos: 116
- Falsos negativos: 160
- Verdaderos positivos: 214

## Conclusión e impacto en el negocio

El modelo obtuvo un Accuracy del 80,38%. Sin embargo, su capacidad para detectar clientes que abandonan el servicio todavía puede mejorar.

Se considera especialmente importante el Recall de la clase Churn, ya que permite identificar a los clientes que realmente abandonan.

La matriz de confusión muestra 160 falsos negativos: clientes que abandonaron el servicio, pero que el modelo no logró detectar. Esto representa oportunidades de retención perdidas para la empresa.

El modelo constituye una primera herramienta de análisis y podría mejorarse priorizando la detección de clientes en riesgo, manteniendo un equilibrio con Precision para evitar campañas de retención innecesarias.

## Instrucciones de ejecución

1. Abrir el notebook `modelado_metricas.ipynb` desde Google Colab.
2. Ejecutar las celdas en orden.
3. El dataset se carga desde una fuente pública mediante una URL.
4. No se requiere cargar archivos adicionales manualmente.


