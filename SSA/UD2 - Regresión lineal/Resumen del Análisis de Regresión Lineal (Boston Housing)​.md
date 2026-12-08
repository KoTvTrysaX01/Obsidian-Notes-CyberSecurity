Este notebook implementa y evalúa un modelo de regresión lineal multivariable utilizando un dataset de precios de viviendas (Boston Housing).
## 1. Carga de Datos y Preprocesamiento
 * Origen de datos: Se cargó el archivo `HousingData.csv` debido a la eliminación de `load_boston` en versiones recientes de `scikit-learn`.
 * Limpieza: Se eliminaron las filas con valores nulos mediante `dropna()`.
 * Variables Predictoras (df): Se seleccionaron las primeras 13 columnas independientes (`CRIM`, `ZN`, `INDUS`, `CHAS`, `NOX`, `RM`, `AGE`, `DIS`, `RAD`, `TAX`, `PTRATIO`, `B`, `LSTAT`).
 * Variable Objetivo (target): Se definió como la última columna del dataframe (`MEDV`), que representa el valor medio de las viviendas.
## 2. Entrenamiento del Modelo
* Se utilizó la librería `scikit-learn` para crear y entrenar un modelo de Regresión Lineal (`LinearRegression`).
* Se validaron dos aproximaciones de entrenamiento obteniendo los mismos resultados:
* Convirtiendo los datos a arreglos de NumPy (`X` e `y`).
* Utilizando directamente los objetos estructurados de Pandas (`df` y `target`).
## 3. Predicción con Nuevos Datos
* Se realizó una predicción para una vivienda de prueba con características específicas (destacando una modificación en la edad de la propiedad a `23.5` años).
* Precio predicho para la vivienda: `25.4875` (en miles de dólares).
## 4. Evaluación del Modelo
* Coeficiente de determinación ($R^2$): El modelo alcanza un $R^2$ de `0.7671`, lo que significa que aproximadamente el 76.71% de la variabilidad del precio de las viviendas es explicada por las variables predictoras seleccionadas.
* Intercepto (Sesgo): El punto de corte del modelo con el eje Y es `32.6801`.
* Coeficientes: Se generó una tabla que asocia el impacto de cada una de las 13 variables independientes con la variación del precio final.