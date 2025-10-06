# TFM - Metodología para la estimación automática de la poda Guyot en la vid mediante visión artificial y redes neuronales
**Universitat Politècnica de València (UPV)**  
**Fecha:** 09/2025  
**Autor:** Sergio Domingo Guitarte  
**Tutor:** Antonio José Sánchez Salmerón 

---

## Descripción del proyecto
Este Trabajo Fin de Máster presenta el diseño, implementación y evaluación de una metodología para la **estimación automática de la poda Guyot en la vid**, empleando técnicas de **visión artificial y redes neuronales profundas**.

La vid es uno de los cultivos más relevantes a nivel socioeconómico, cuya productividad y calidad dependen en gran medida de la poda. Esta tarea, tradicionalmente manual, puede beneficiarse de técnicas de automatización basadas en visión artificial y aprendizaje profundo, proporcionando eficiencia, precisión y reducción de costes.

---

## Objetivos principales
- Desarrollar e implementar una metodología automática para la **poda Guyot** mediante detección de yemas, segmentación de la estructura de la vid y determinación de puntos de corte.  
- Entrenar y evaluar modelos basados en **redes neuronales convolucionales** (YOLO para detección y U-Net para segmentación).  
- Integrar los modelos en un algoritmo de poda que permita la estimación visual completa de los puntos de corte.  
- Diseñar una **aplicación de escritorio demostrativa** que reúna los modelos entrenados de forma modular y visual.  

---

## Metodología
El proyecto sigue una metodología experimental y de ingeniería aplicada, estructurada en las siguientes fases:

1. **Adquisición y preparación de datos:** uso del dataset público *3D2cut Single Guyot*.  
2. **Entrenamiento de modelos de detección y segmentación:** utilizando *PyTorch*, *OpenCV* y *Albumentations*, ejecutados en *Google Colab* con soporte GPU.  
3. **Implementación del algoritmo de poda:** basado en funciones de *scikit-image* para la esqueletización y el análisis geométrico de la vid.  
4. **Diseño de la aplicación de escritorio:** integración visual de resultados, permitiendo subir imágenes o capturarlas por cámara web.  

---

## Tecnologías y herramientas utilizadas
- **Python**  
- **PyTorch** y **Albumentations**: entrenamiento y aumento de datos.  
- **OpenCV** y **scikit-image**: procesamiento y análisis geométrico de imágenes.  
- **Google Colab (GPU)**: entorno de entrenamiento.  
- **YOLO** y **U-Net**: arquitecturas de redes neuronales utilizadas.  

---


## Confidencialidad
Por motivos de confidencialidad, el contenido completo de este Trabajo Fin de Máster no se publica en este repositorio.  
Este repositorio tiene únicamente carácter informativo y resume los objetivos, metodología y alcance general del proyecto.  

---

## Cita sugerida
Domingo Guitarte, S. (2025). *Diseño, implementación y evaluación de una metodología para la estimación automática de la poda Guyot en la vid basada en visión artificial con redes neuronales*.  
Universitat Politècnica de València, Escuela Técnica Superior de Ingeniería Informática.
