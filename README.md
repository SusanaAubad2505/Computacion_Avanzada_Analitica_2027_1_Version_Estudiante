# Computación Avanzada y Analítica — 2027-1

**Universidad EIA**  
**Material académico para estudiantes**

## ¡Bienvenidos!

Este repositorio contiene los materiales de apoyo para la asignatura **Computación Avanzada y Analítica**, correspondiente al periodo académico **2027-1** de la Universidad EIA.

Durante el curso utilizaremos Python para explorar y analizar datos científicos, construir modelos de aprendizaje automático y aplicar herramientas computacionales a problemas relacionados con la Física.

El repositorio está organizado por semanas para que puedan encontrar fácilmente las presentaciones, notebooks y ejercicios independientes asociados a cada tema. También incluye los recursos para desarrollar el proyecto final y preparar su presentación y sustentación.

La idea central del curso es que **no basta con que el código funcione: es necesario comprender los métodos, justificar las decisiones e interpretar los resultados desde el contexto científico y físico.**

## ¿Qué aprenderemos?

Al finalizar el curso se espera que puedan:

- Manipular, limpiar y explorar conjuntos de datos científicos.
- Aplicar herramientas de estadística descriptiva y visualización.
- Construir y transformar características a partir de variables y relaciones físicas.
- Comprender las bases del aprendizaje automático supervisado y no supervisado.
- Implementar algoritmos de agrupamiento, clasificación y regresión.
- Evaluar y comparar modelos mediante métricas apropiadas.
- Interpretar los resultados, reconocer las limitaciones de los modelos y comunicar conclusiones.
- Desarrollar un análisis computacional reproducible mediante Python y Jupyter Notebook.

## Organización del repositorio

El repositorio está organizado de la siguiente manera:

| Carpeta o archivo | ¿Qué contiene? |
|---|---|
| `Semana_01/` a `Semana_16/` | Material de estudio y práctica de cada semana: presentaciones, notebooks y ejercicios independientes. |
| `Semana_17/` | Recursos para desarrollar y organizar el proyecto final. |
| `Semana_18/` | Instructivo y formato de evaluación para la presentación y sustentación del proyecto. |
| `Entregas/` | Ejercicios independientes organizados en cuatro bloques de entrega. |
| `Plan_de_Curso_Fisica_Computacional_II.pdf` | Documento de planeación de la asignatura. |

## Recorrido semana a semana

### Semana 00 — Presentación del curso

Conoceremos la organización general de la asignatura, la metodología de trabajo, las entregas, las evaluaciones y las reglas que orientarán el desarrollo del semestre.

### Semana 01 — Introducción a la ciencia de datos y Python científico

- Ciencia de datos aplicada a problemas de Física.
- Ciclo de trabajo de un análisis científico.
- Repaso de Python: variables, tipos, operaciones, estructuras y funciones.
- Introducción a NumPy.
- Visualización de mediciones físicas con Matplotlib.
- Análisis inicial de datos de movimiento.

### Semana 02 — Manipulación de datos con NumPy y Pandas

- Arreglos NumPy, dimensiones, indexación y slicing.
- Operaciones vectorizadas y broadcasting.
- Series y DataFrames de Pandas.
- Lectura y escritura de archivos CSV.
- Selección, filtrado, transformación y agrupación de datos.

### Semana 03 — Limpieza y preparación de datos

- Calidad de datos experimentales.
- Identificación de valores faltantes y duplicados.
- Detección de valores atípicos e inconsistencias.
- Limpieza y transformación con Pandas.
- Validación y documentación de los datos preparados.

### Semana 04 — Estadística descriptiva y visualización univariada

- Tipos de variables y escalas de medición.
- Media, mediana y moda.
- Rango, varianza y desviación estándar.
- Cuantiles, percentiles y cuartiles.
- Histogramas y diagramas de caja.
- Interpretación estadística de mediciones físicas.

### Semana 05 — Visualización multivariada y análisis de relaciones

- Diagramas de dispersión y relaciones entre variables.
- Visualización multivariada.
- Covarianza y correlación.
- Correlación de Pearson y Spearman.
- Matrices de correlación y mapas de calor.
- Diferencia entre correlación y causalidad.

### Semana 06 — Ingeniería de características y transformación de datos

- Construcción de características a partir de variables físicas.
- Transformaciones matemáticas.
- Normalización Min-Max.
- Estandarización Z-score.
- Efectos del escalamiento.
- Introducción a la reducción de dimensionalidad mediante PCA.

### Semana 07 — Introducción al aprendizaje automático

- Conceptos fundamentales de Machine Learning.
- Aprendizaje supervisado y no supervisado.
- Clasificación y regresión.
- Variables predictoras y variable objetivo.
- División de datos en entrenamiento, validación y prueba.
- Primeros modelos con Scikit-learn.

### Semana 08 — Distancias, similitud y métricas de evaluación

- Normas vectoriales y concepto de distancia.
- Distancias euclidiana, Manhattan y Minkowski.
- Interpretación geométrica.
- Efecto de las escalas sobre las distancias.
- Matriz de confusión y métricas de clasificación.
- MAE, MSE y RMSE para regresión.

### Semana 09 — Aprendizaje no supervisado: K-Means

- Fundamentos del aprendizaje no supervisado.
- Agrupamiento de observaciones.
- Algoritmo K-Means.
- Centroides, asignación y actualización de grupos.
- Selección del número de grupos.
- Método del codo y coeficiente silhouette.
- Implementación e interpretación de resultados.

### Semana 10 — Aprendizaje supervisado: K-Nearest Neighbors (KNN)

- Fundamentos de clasificación supervisada.
- Algoritmo KNN.
- Distancias y vecinos más cercanos.
- Selección del número de vecinos K.
- Efecto del escalamiento.
- Implementación y evaluación de modelos.

### Semana 11 — Regresión lineal y predicción

- Fundamentos de regresión.
- Regresión lineal simple.
- Pendiente e intercepto.
- Método de mínimos cuadrados.
- Residuos y evaluación del modelo.
- Regresión lineal múltiple.
- Aplicaciones a problemas científicos.

### Semana 12 — Regresión avanzada y evaluación de modelos

- Regresión polinómica.
- Transformación de características.
- Comparación de grados polinómicos.
- Subajuste y sobreajuste.
- Compromiso sesgo-varianza.
- Validación y generalización de modelos.

### Semana 13 — Árboles de decisión

- Estructura de un árbol de decisión.
- Nodos, ramas y hojas.
- Reglas de decisión.
- Criterios Gini y entropía.
- Profundidad y complejidad del árbol.
- Implementación, visualización e interpretación.

### Semana 14 — Random Forest y métodos de ensamble

- Fundamentos de los métodos de ensamble.
- Bootstrap y observaciones fuera de bolsa (OOB).
- Bagging.
- Construcción de Random Forest.
- Clasificación y regresión.
- Importancia de características.
- Comparación con árboles individuales.

### Semana 15 — Support Vector Machines (SVM)

- Hiperplanos y fronteras de decisión.
- Márgenes y vectores de soporte.
- Margen suave y parámetro C.
- Kernels lineal, polinómico y RBF.
- Parámetro gamma.
- Escalamiento de características.
- Implementación y evaluación de SVM.

### Semana 16 — Comparación de modelos y aplicaciones científicas

- Comparación de algoritmos de aprendizaje automático.
- Selección de métricas según el problema.
- Validación y generalización.
- Fuga de información.
- Flujo de trabajo completo de Machine Learning.
- Interpretación física y comunicación de resultados.

### Semana 17 — Desarrollo del proyecto final

Esta semana está dedicada a organizar y consolidar el proyecto integrador.

Se trabajará en:

- Definición de la pregunta científica y los objetivos.
- Selección y descripción de los datos.
- Exploración y preparación de la información.
- Selección y justificación de los métodos.
- Implementación y reproducibilidad del análisis.
- Evaluación e interpretación de resultados.
- Preparación de la presentación final.

En esta carpeta encontrarán la **guía de trabajo del proyecto**, la **plantilla de notebook** y la **presentación de la semana**.

### Semana 18 — Presentación y sustentación del proyecto final

La última semana está dedicada al cierre del curso mediante dos sesiones:

1. **Asesoría y preparación:** espacio para resolver preguntas, recibir orientación y revisar los últimos detalles del proyecto.
2. **Presentaciones y sustentaciones:** socialización de los resultados, explicación de las decisiones metodológicas y respuesta a preguntas.

En esta carpeta encontrarán el instructivo para estudiantes y el formato de evaluación de la sustentación.

## ¿Qué materiales encontrarán en cada semana?

Las semanas 1 a 16 contienen los siguientes recursos:

| Material | Descripción |
|---|---|
| **Presentación (PDF)** | Diapositivas utilizadas para estudiar los conceptos y fundamentos de cada tema. |
| **Notebook (`.ipynb`)** | Desarrollo práctico con explicaciones, código Python, ejemplos y visualizaciones. |
| **Ejercicios independientes (PDF)** | Actividades para practicar y profundizar los contenidos de la semana. |

Las semanas 17 y 18 contienen materiales específicos para el proyecto final y su sustentación.

## Entregas de ejercicios independientes

Los ejercicios independientes están organizados en cuatro bloques:

| Entrega | Semanas | Contenidos generales |
|---|---|---|
| **Entrega 1** | 1, 2 y 3 | Python científico, manipulación, limpieza y preparación de datos. |
| **Entrega 2** | 4, 5 y 6 | Estadística descriptiva, visualización, relaciones e ingeniería de características. |
| **Entrega 3** | 9, 10, 11 y 12 | K-Means, KNN, regresión lineal y regresión avanzada. |
| **Entrega 4** | 13, 14, 15 y 16 | Árboles de decisión, Random Forest, SVM y comparación de modelos. |

Cada carpeta contiene los ejercicios correspondientes a las semanas indicadas.

**Importante:** revisen las instrucciones de cada actividad y las fechas de entrega comunicadas por el docente. No esperen hasta el último momento para preparar y cargar sus archivos.

## Herramientas y tecnologías

Durante el curso utilizaremos principalmente:

- **Python:** lenguaje de programación.
- **Jupyter Notebook:** entorno para desarrollar análisis reproducibles.
- **NumPy:** cálculo numérico y operaciones con arreglos.
- **Pandas:** manipulación y análisis de datos.
- **Matplotlib:** visualización de datos.
- **Scikit-learn:** preparación, entrenamiento y evaluación de modelos de aprendizaje automático.

Se recomienda tener instalado Python y Jupyter Notebook, o utilizar un entorno compatible indicado por el docente.

## ¿Cómo aprovechar los materiales?

Una ruta de trabajo recomendada para cada semana es:

1. Revisar la presentación antes o después de la clase para reconocer los conceptos principales.
2. Seguir el notebook y ejecutar las celdas de código para comprender los procedimientos.
3. Modificar los ejemplos y observar cómo cambian los resultados.
4. Resolver los ejercicios independientes sin limitarse a copiar el código de los ejemplos.
5. Interpretar los resultados y explicar qué significan en el contexto del problema.
6. Guardar el trabajo de manera organizada y verificar que los notebooks puedan ejecutarse correctamente.

## Recomendaciones para trabajar con notebooks

- Ejecuten las celdas en orden.
- Lean las explicaciones en Markdown antes de ejecutar el código.
- No se limiten a copiar y pegar: prueben cambios en los parámetros y observen sus efectos.
- Utilicen nombres descriptivos para las variables.
- Incluyan comentarios cuando ayuden a comprender el procedimiento.
- Verifiquen las unidades de las variables físicas.
- Interpreten las tablas y gráficas obtenidas.
- Antes de entregar, ejecuten el notebook desde el inicio para comprobar que no tenga errores.

## Proyecto final

El proyecto integrador permitirá aplicar los conocimientos desarrollados durante el semestre a un problema de interés científico.

El trabajo deberá mostrar una pregunta clara, datos apropiados, un proceso de preparación y análisis, una metodología justificada, resultados evaluados e interpretaciones coherentes con el contexto físico.

La guía de trabajo y la plantilla de notebook se encuentran en la carpeta `Semana_17/`. El instructivo de presentación y sustentación está disponible en `Semana_18/`.

## Planeación de la asignatura

En la raíz del repositorio también encontrarán el documento:

`Plan_de_Curso_Fisica_Computacional_II.pdf`

Este archivo contiene la planeación general de la asignatura y sirve como referencia para consultar la organización del curso.

---

## ¡Comencemos!

La programación científica y el aprendizaje automático son herramientas para formular preguntas, analizar evidencia y construir explicaciones. El objetivo de este curso es aprender a utilizarlas con criterio, rigor y sentido físico.

**Universidad EIA**  
**Computación Avanzada y Analítica — 2027-1**  
**Repositorio de materiales académicos para estudiantes**
