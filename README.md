# Análisis Multivariante del Comportamiento de Compra

**Autor:** Jesús Albarracín Romero  
**Universidad:** Universidad de Murcia - Grado en Ciencia e Ingeniería de Datos  

## Descripción del Proyecto
Este repositorio contiene un análisis exhaustivo del comportamiento de compra de los consumidores utilizando técnicas avanzadas de estadística multivariante. El objetivo principal es extraer inteligencia de negocio accionable, transformar datos comerciales brutos en estrategias de fidelización y segmentar a los clientes según su valor y riesgo de fuga.

## Tecnologías y Técnicas Utilizadas
El proyecto ha sido desarrollado íntegramente en **R**, aplicando los siguientes modelos y algoritmos:
* **Análisis Exploratorio de Datos (EDA)** 
* **Análisis de Componentes Principales (PCA):** Reducción de dimensionalidad y extracción de factores ocultos.
* **Análisis Clúster (K-Means):** Segmentación de perfiles de clientes.
* **Regresión Lineal Múltiple:** Evaluación del impacto de variables logísticas y estéticas en la satisfacción.
* **Descenso de Gradiente:** Programación del algoritmo de optimización para validar los pesos del modelo lineal.
* **Regresión Logística:** Predicción probabilística de la satisfacción del usuario.

## Estructura del Repositorio
* `shopping_behaviour_updated.csv`: Conjunto de datos original extraído de Kaggle.
* `Analisis_Comportamiento_Compra_JesusAlbarracinRomero.pdf`: Informe final completo con la justificación matemática, gráficas y conclusiones de negocio.
* `analisis_durante_compras.qmd`: DOcumento de Quarto con todo el código fuente del proyecto.

## Principales Conclusiones 
1. **El historial de compras es clave:** Es el eje estructurador del comportamiento del usuario.
2. **Segmentación de riesgo:** Se identificó un segmento de clientes de edad madura con un alto nivel de gasto pero con una tendencia oculta a la insatisfacción.
3. **La estética vende más que el descuento:** El modelo demostró que los colores vivos y primarios son el mayor impulsor de la satisfacción, mientras que las compras con descuento generan expectativas no cumplidas que penalizan las reseñas.
4. **Prevención algorítmica:** El modelo de regresión logística desarrollado permite automatizar las políticas de retención de clientes evaluando el riesgo de cada uno de ellos en tiempo real, evitando malgastar presupuesto en segmentos de bajo riesgo.
