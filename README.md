# TFM · Sistema híbrido de moderación de contenido (DistilBERT + HITL + Aprendizaje Activo)

Código y experimentos del Trabajo Fin de Máster sobre un sistema híbrido de moderación de contenido tóxico, combinando un clasificador fine-tuneado (DistilBERT) con un mecanismo de umbral de confianza para revisión humana (HITL) y un protocolo de aprendizaje activo. Incluye comparativas frente a un baseline TF-IDF + regresión logística, BERTweet y evaluación zero-shot con Qwen3-0.6B.

## Contenido del repositorio

- `tfm_moderacion.ipynb` — cuaderno principal: preprocesamiento de los conjuntos de datos, entrenamiento y evaluación de los modelos, mecanismo de umbral de confianza, experimentos de aprendizaje activo y generación de las figuras y tablas de la memoria.
- `plantilla (1).tex` — fuente LaTeX de la memoria (requiere la plantilla oficial `estilo_unir-1.sty` y el logotipo institucional, no incluidos por no ser de mi autoría).
- `figures/` — figuras generadas por el cuaderno e incluidas en la memoria.
- `data/processed/` — artefactos de resultados (predicciones, matrices `.npz`, análisis de errores) usados para generar figuras y tablas. Los datasets preprocesados de gran tamaño (Jigsaw, HateXplain, OLID) no se incluyen; se regeneran ejecutando las celdas de preprocesamiento del cuaderno.
- `model_timing_results.csv` — tiempos de inferencia comparados entre modelos.

## Datasets originales

Los conjuntos de datos utilizados son públicos y deben descargarse de sus fuentes oficiales:

- Jigsaw Toxic Comment Classification Challenge (Kaggle)
- HateXplain
- OLID (Offensive Language Identification Dataset)

## Checkpoints de modelos

Los checkpoints de los modelos entrenados (DistilBERT por dataset, BERTweet) no se incluyen en este repositorio por su tamaño. Se generan ejecutando las celdas de entrenamiento del cuaderno.

## Uso de herramientas de IA

Ver el apéndice "Declaración de uso de herramientas de inteligencia artificial" en la memoria (`plantilla (1).tex`).
