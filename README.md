# 📊 Proyecto de Análisis de Evasión de Clientes (Churn Analysis)

## 📌 Descripción del Proyecto

Este proyecto tiene como objetivo analizar el comportamiento de los clientes en relación con la evasión (churn), identificando patrones y factores asociados a la cancelación del servicio.

A través de un Análisis Exploratorio de Datos, se busca comprender la distribución de la evasión en función de variables categóricas y numéricas, con el fin de obtener insights estratégicos que puedan contribuir a la reducción de la tasa de cancelación de clientes y mejorar la toma de decisiones empresariales.

El análisis fue desarrollado en un notebook de Google Colab, utilizando herramientas de Python para análisis de datos y visualización.


---

## ⚙️ Tecnologías y Librerías Utilizadas

Python 3.10+

Pandas → Manipulación y análisis de datos.

NumPy → Operaciones numéricas y estadísticas.

Matplotlib → Visualización de gráficos básicos.

Seaborn → Visualizaciones avanzadas y análisis estadístico.



---

##  📂 Estructura del Proyecto

**Telecom_X.ipynb**  → Contiene el análisis completo con limpieza, procesamiento de datos, visualizaciones y conclusiones.

**README.md** →  Documento guía del proyecto, con instrucciones de instalación, dependencias y uso.




---

## 🚀 Ejecución del Proyecto

El proyecto se ejecuta en **Google Colab**, por lo que no requiere instalación local.  
Sin embargo, se utilizaron las siguientes librerías de Python:

- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`

Estas librerías ya están incluidas por defecto en Colab. En caso de ejecución local, pueden instalarse con:

`pip install pandas numpy matplotlib seaborn`




---

## 🚀 Cómo Ejecutar el Proyecto

1. Abre el notebook en Google Colab desde el siguiente enlace:
👉 [https://colab.research.google.com/drive/1X2XIPfdIsOnMtckJ3pv6N4p4riygNmF8#scrollTo=xqevkld7QwCs&uniqifier=3]


2. Ejecuta las celdas en orden, desde la carga de datos hasta la generación de conclusiones.


3. Visualiza los gráficos generados para interpretar los patrones de evasión.




---

## 🛠️ Flujo de Trabajo

1. Carga de Datos

Se importaron los datos en la variable data.

Posteriormente, se creó el DataFrame df_transformado, que concentró la información limpia y lista para análisis.

2. Limpieza y Transformación

Identificación y tratamiento de valores faltantes.

Estandarización de variables categóricas y numéricas.

Creación de df_transformado con la información procesada.

3. Análisis Exploratorio de Datos (EDA)

Distribución de evasión en variables categóricas (género, contrato, método de pago).

Distribución de evasión en variables numéricas (tiempo de contrato, total gastado).

Visualizaciones con gráficos de barras, densidad y comparaciones para identificar patrones

4. Conclusiones e Insights

Identificación de perfiles de clientes con mayor probabilidad de evasión.

Relación entre el gasto total, el tiempo de contrato y la cancelación del servicio.

Hallazgos que permiten orientar estrategias de retención.

5. Recomendaciones

Implementación de estrategias diferenciadas según perfiles de clientes.

Enfoque en contratos de corto plazo y clientes con facturación más baja, donde la evasión es más frecuente.

Optimización de métodos de pago y atención personalizada para segmentos críticos.


---



---

## 📌 Posibles Problemas y Soluciones

Datos incompletos o con valores nulos → Se aplicaron técnicas de limpieza y tratamiento de datos.

Desbalance en la variable de evasión → Uso de visualizaciones proporcionales para una mejor interpretación.



---

## ✅ Resultados Esperados

Una visión clara de los factores que influyen en la evasión de clientes.

Identificación de segmentos de clientes más propensos a cancelar el servicio.

Conjunto de insights accionables para apoyar la toma de decisiones estratégicas en retención.


---

## 👤 Autor

📌 Evelyn Pareja Rios

🔹 Estudiante del programa ONE - Alura

🔹 Enfoque en análisis de datos

🔹 Contacto: [https://www.linkedin.com/in/evelynparejarios]



