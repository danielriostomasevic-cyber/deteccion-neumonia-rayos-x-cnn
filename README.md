# 🫁 Detección de Neumonía en Rayos X mediante CNN

## 📌 Descripción del Proyecto

Este proyecto desarrolla un modelo de red neuronal convolucional (CNN) para la clasificación automática de imágenes de rayos X de tórax en dos categorías:

- Normal
- Neumonía

El objetivo es demostrar la aplicación de técnicas de Deep Learning en imágenes médicas, incluyendo ajuste de hiperparámetros, técnicas de ensamble y despliegue mediante API REST.

---

## 📊 Dataset

Se utilizó el dataset "Chest X-Ray Images (Pneumonia)" disponible en Kaggle.

Características principales:

- Más de 5.000 imágenes de entrenamiento
- 624 imágenes de prueba
- Problema de clasificación binaria
- Presencia de desbalance entre clases

---

## 🧠 Modelos Implementados

Durante el proyecto se desarrollaron y evaluaron distintas estrategias:

1. CNN base
2. CNN ajustada con Dropout (tuning)
3. Ensemble Learning (soft voting)
4. CNN con class_weight para manejar desbalance

El modelo seleccionado para despliegue fue el entrenado con `class_weight`, ya que mostró un mejor equilibrio entre clases.

---

## 📈 Resultados

Accuracy aproximada en conjunto de prueba: ~75%

Observaciones:

- Alto recall para detección de neumonía
- Menor desempeño en detección de casos normales
- El desbalance del dataset afecta la generalización

Se incluyen matrices de confusión y métricas detalladas dentro del notebook.

---

## 🚀 Despliegue como API REST

El modelo fue exportado y desplegado mediante:

- FastAPI
- Uvicorn
- Ngrok

La API permite enviar una imagen mediante solicitud POST y obtener como respuesta una predicción en formato JSON:

```json
{
  "prediction": "Neumonía"
}
```
