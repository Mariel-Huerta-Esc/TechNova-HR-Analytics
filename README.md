# TechNova-HR-Analytics
Proyecto de análisis exploratorio de datos y dashboard en Power BI enfocado en salarios, edades y patrones departamentales de empleados.


# TechNova HR Analytics – Exploratory Data Analysis & Power BI

## Descripción del proyecto

Este proyecto consiste en un análisis exploratorio de datos (EDA) enfocado en la estructura demográfica y salarial de los empleados de una empresa ficticia del sector tecnológico llamada **TechNova Solutions S.A. de C.V.**

El objetivo principal fue analizar la distribución de edades y salarios de los empleados, identificar patrones entre variables y explorar posibles diferencias salariales entre departamentos utilizando Python y posteriormente Power BI para visualización interactiva.

---

## Objetivos del análisis

* Analizar la distribución de edad y salario de los empleados.
* Examinar la relación entre edad y salario.
* Identificar diferencias salariales entre departamentos.
* Detectar patrones útiles para futuras decisiones de contratación y compensación.

---

## Dataset

El conjunto de datos contiene información de aproximadamente 100 empleados y las siguientes variables:

* `id` → identificador único del empleado
* `nombre` → nombre del empleado
* `edad` → edad actual
* `salario` → salario mensual en pesos mexicanos
* `departamento` → área de trabajo

---

## Limpieza y preparación de datos

Durante el proceso de limpieza se realizaron las siguientes acciones:

* Ordenamiento alfabético de registros.
* Corrección de valores no numéricos en la columna de edad.
* Reemplazo de valores faltantes (`NaN`) en salario utilizando imputación por media.
* Sustitución de valores faltantes en departamento por la categoría `"Desconocido"`.

---

## Principales hallazgos

### Distribución de edades

* La plantilla laboral presenta una distribución equilibrada.
* Edad promedio: **31.23 años**
* Moda: **28 años**

### Análisis salarial

* Salario promedio: **$53,758 MXN**
* La distribución salarial mostró un comportamiento relativamente simétrico.
* No se detectaron valores atípicos significativos.

### Correlación edad-salario

* Se identificó una correlación positiva alta entre edad y salario (**r = 0.976**).
* Esto sugiere una posible relación entre experiencia y nivel salarial.

### Análisis por departamento

* Recursos Humanos presentó el salario promedio más alto.
* Las diferencias salariales entre departamentos fueron moderadas, indicando una estructura salarial relativamente equilibrada.

---

## Visualizaciones realizadas

* Histogramas de distribución de edad y salario
* Diagramas de dispersión
* Mapas de calor de correlación
* Comparativas salariales por departamento

---

## Herramientas utilizadas

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook
* Power BI (en desarrollo)

---

## Estado del proyecto

* Análisis exploratorio completado
* Dashboard interactivo en Power BI en desarrollo

---

## Autor

**Mariel Huerta**
C. Mariel Huerta Escobar | Data Analytics & Business Intelligence
