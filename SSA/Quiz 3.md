## 1. Exploración Inicial de Datos con Pandas

**Pregunta:**  
¿Cuáles son las funciones principales de la librería `pandas` utilizadas para evaluar la estructura inicial, los tipos de datos y las estadísticas descriptivas de un conjunto de datos?

**Respuesta:**  
En el Análisis Exploratorio de Datos (EDA), se emplean tres funciones fundamentales de `pandas`:

- `df.head()`: Muestra las primeras filas del conjunto de datos (por defecto, las primeras 5), permitiendo inspeccionar visualmente la alineación de las columnas, la presencia de caracteres extraños y la forma general del DataFrame.
- `df.info()`: Proporciona un resumen de la estructura del DataFrame, incluyendo el número total de filas y columnas, los nombres de cada campo, la cantidad de valores no nulos y los tipos de datos asignados a cada variable (`int64`, `float64`, `object`, etc.).
- `df.describe()`: Genera estadísticas descriptivas sumarias para las variables numéricas, mostrando métricas esenciales como el conteo, la media, la desviación estándar, los valores mínimo y máximo, y los percentiles principales (25%, 50% o mediana, y 75%).

---

## 2. Reportes Interactivos Automáticos con DataPrep

**Pregunta:**  
¿En qué consiste el uso de la herramienta `DataPrep` mediante su módulo `create_report` y cuál es su ventaja frente a la exploración manual?

**Respuesta:**  
`DataPrep` es una biblioteca de Python diseñada para acelerar el Análisis Exploratorio de Datos. A través de la función `create_report(df)`, genera de forma automatizada un informe interactivo en formato HTML que incluye:

- Análisis detallado de distribuciones para variables numéricas y categóricas.
- Gráficos de correlación entre características.
- Diagnósticos automáticos sobre valores nulos, valores duplicados y variables con alta cardinalidad o desbalance.

La principal ventaja frente a la exploración manual con `pandas` es la velocidad y exhaustividad con la que permite identificar anomalías, patrones ocultos y problemas de calidad de datos en una sola línea de código, reduciendo significativamente el tiempo dedicado al EDA inicial.

---

## 3. Identificación y Limpieza de Valores Nulos Representados por Caracteres

**Pregunta:**  
¿Cómo deben identificarse y gestionarse los valores faltantes cuando están codificados como espacios en blanco (`' '`) o caracteres especiales (como `'?'`) en lugar del valor tradicional `NaN`?

**Respuesta:**  
En muchos conjuntos de datos reales, los datos ausentes no vienen etiquetados explícitamente como `NaN` o `None`, sino como cadenas de texto tales como `'?'`, `' '` o `'N/A'`.

El procedimiento recomendado consta de:

1. **Identificación y Reemplazo:** Detectar dichos caracteres y reemplazarlos por el objeto `np.nan` de NumPy (o mediante parámetros de carga en `pandas` como `na_values=['?', ' ']`).
2. **Evaluación de Impacto:** Cuantificar la proporción de filas afectadas por columna.
3. **Eliminación Directa (si < 5%):** Si la proporción de filas con valores faltantes en columnas categóricas (como `workclass` o `race`) representa un porcentaje menor al 5% del total del conjunto de datos, la eliminación de esas filas es una estrategia válida e higiénica, ya que no distorsiona sustancialmente la distribución general ni reduce drásticamente el tamaño de la muestra.

---

## 4. Limpieza de Cadenas de Texto y Conversión Binaria

**Pregunta:**  
En la variable categórica binaria `sex` (con valores como `' Male'` o `' Female'`), ¿por qué es necesario realizar una limpieza previa de espacios en blanco antes de la conversión numérico-binaria?

**Respuesta:**  
Los valores en formato de texto suelen contener espacios en blanco adicionales al inicio o al final (ej. `' Male'` en lugar de `'Male'`), lo cual hace que los métodos de filtrado exacto o reemplazo de cadenas fallen si no coinciden literalmente.

El flujo de tratamiento adecuado requiere:

1. **Eliminación de espacios:** Aplicar la función de cadenas de pandas `.str.strip()` para limpiar cualquier espacio sobrante en las cadenas.
2. **Mapeo o Sustitución Manual:** Transformar la variable en un formato binario computable asignando el valor `1` a una de las categorías (ej. `'Male'`) y `0` a la otra (ej. `'Female'`). Esto permite que los algoritmos matemáticos procesen la variable de manera directa.

---

## 5. Codificación de Variables Categóricas Ordinales con LabelEncoder

**Pregunta:**  
¿Qué es el transformador `LabelEncoder` de scikit-learn y en qué escenarios de preparación de datos es apropiado utilizarlo?

**Respuesta:**  
`LabelEncoder` es un módulo de preprocesamiento que mapea cada nivel único de una variable categórica de texto a un número entero consecutivo (por ejemplo, asignando $0, 1, 2, \dots, k-1$ para $k$ categorías únicas).

- **Escenario de Aplicación:** Es apropiado para columnas categóricas donde existe una relación ordinal implícita entre las clases (donde un número mayor refleja un nivel o jerarquía superior, como niveles educativos o calificaciones) o para codificar el vector objetivo de etiquetas (_target label_).
- **Precaución:** Si se aplica sobre variables categóricas nominales sin orden inherente (como profesiones o razas), los modelos lineales o basados en distancias podrían interpretar erróneamente que un valor numérico más alto implica mayor jerarquía o peso en la ecuación.

---

## 6. Codificación Nominal con One-Hot Encoding (get_dummies)

**Pregunta:**  
¿Por qué se prefiere el uso de One-Hot Encoding (`pd.get_dummies`) para variables categóricas nominales como `race` y qué problema evita respecto a la codificación escalar?

**Respuesta:**  
One-Hot Encoding transforma una variable categórica con $k$ niveles en $k$ columnas binarias independientes (variables _dummy_), donde cada columna contiene un $1$ si la observación pertenece a esa categoría y un $0$ en caso contrario.

- **Ventaja Principal:** Evita imponer un orden o jerarquía artificial inexistente sobre categorías nominales (como etnias, colores o ciudades). Si se usara una codificación escalar (0, 1, 2, 3), un modelo lineal asumiría erróneamente que la categoría `3` es tres veces "mayor" que la categoría `1`.
- **Resultado:** Permite que el modelo aprenda un coeficiente o peso independiente para cada categoría sin distorsionar la geometría del espacio de características.

---

## 7. Codificación Eficiente de Categóricas con Alta Cardinalidad (`cat.codes`)

**Pregunta:**  
¿Qué ventaja ofrece el método `.cat.codes` de `pandas` al trabajar con variables categóricas de alta cardinalidad como `occupation`, `marital-status` o `native-country`?

**Respuesta:**  
Cuando una variable categórica posee muchas categorías distintas (alta cardinalidad), la aplicación de One-Hot Encoding crearía decenas o cientos de columnas nuevas, aumentando de manera drástica la dimensionalidad de la matriz de datos (problema conocido como _curse of dimensionality_) y elevando el consumo de memoria RAM.

El método `.cat.codes` convierte la columna al tipo de dato `category` de `pandas` y asigna a cada nivel un identificador entero. Sus ventajas son:

1. **Eficiencia Computacional:** Conserva la matriz en un formato unidimensional sin expandir el número de columnas del DataFrame.
2. **Optimizada para Algoritmos de Árbol:** Es ideal para algoritmos basados en árboles de decisión (como Random Forest o XGBoost), los cuales pueden realizar cortes sobre variables codificadas por categorías sin sufrir por la alta dimensionalidad de las variables _dummy_.

---

## 8. Imputación Lógica Agrupada

**Pregunta:**  
¿En qué consiste la técnica de imputación por relaciones lógicas y cómo se aplica al rellenar valores faltantes en variables como `education-num` agrupando por `education`?

**Respuesta:**  
La imputación por relaciones lógicas o condicionales consiste en rellenar los datos ausentes de una variable utilizando la información proporcionada por otra variable fuertemente correlacionada en el mismo registro, en lugar de usar un promedio global.

- **Ejemplo Práctico:** Si en la columna numérica `education-num` existen valores nulos, en lugar de reemplazar esos nulos con el promedio de toda la población (lo que introduciría ruido), se calcula la media o mediana de `education-num` agrupando previamente por el nivel educativo categórico correspondiente (`education`). Así, a un registro con `education = 'Bachelors'` se le imputará el valor exacto característico de los graduados universitarios, manteniendo la coherencia lógica interna del conjunto de datos.

---

## 9. Discretización en Contenedores (Binning) y Variables Dummy

**Pregunta:**  
¿Cuál es el propósito de discretizar una variable numérica continua como `hours-per-week` mediante la técnica de _binning_ y expandirla posteriormente con variables _dummy_?

**Respuesta:**  
La discretización o _binning_ transforma una variable continua en intervalos o rangos categóricos ordenados (por ejemplo, convirtiendo `hours-per-week` en contenedores como: _Inactividad_, _Medio tiempo_, _Jornada completa_, _Overtime_).

**Propósitos principales:**

1. **Captura de Efectos No Lineales:** Permite que el modelo trate de forma diferenciada comportamientos que cambian drásticamente entre rangos de horas trabajadas (ej. la transición de tiempo parcial a tiempo completo), los cuales no siempre siguen una relación estrictamente lineal.
2. **Transformación Categórica:** Al combinar el _binning_ con la posterior expansión en variables _dummy_, el modelo puede aprender coeficientes específicos para cada segmento laboral, simplificando la interpretación y mejorando la robustez ante valores atípicos (_outliers_).

---

## 10. Imputación Avanzada con Machine Learning (RandomForestRegressor)

**Pregunta:**  
¿Cómo funciona el proceso de imputación avanzada de datos faltantes utilizando un modelo `RandomForestRegressor` en una variable como `age`?

**Respuesta:**  
La imputación mediante Machine Learning trata la estimación del valor faltante como un problema de predicción supervisada:

1. **División del Dataset:** El conjunto de datos se divide en dos partes:
    - _Conjunto de Entrenamiento del Imputador:_ Registros que **sí** contienen el valor de la variable de interés (`age`).
    - _Conjunto a Imputar:_ Registros donde el valor de `age` es nulo.
2. **Selección de Predictores:** Se seleccionan otras características numéricas o codificadas previamente presentes en los datos (como `education-num`, `hours-per-week`, `relationship`).
3. **Entrenamiento y Predicción:** Se entrena un `RandomForestRegressor` con el conjunto completo para aprender las relaciones complejas y no lineales entre los predictores y la edad. Posteriormente, el modelo entrenado predice los valores de `age` para las observaciones que tenían datos nulos, logrando una imputación mucho más precisa que la media o mediana simple.

---

## 11. Estandarización Numérica mediante Z-score (StandardScaler)

**Pregunta:**  
¿Qué fórmula matemática aplica `StandardScaler` sobre las características numéricas y por qué es indispensable antes de entrenar ciertos algoritmos de Machine Learning?

**Respuesta:**  
`StandardScaler` realiza la estandarización Z-score, transformando cada valor $x$ de una columna según la siguiente ecuación:

$$z = \frac{x - \mu}{\sigma}$$

Donde $\mu$ es la media de la característica y $\sigma$ es su desviación estándar. La variable resultante $z$ tendrá una media de $0$ y una desviación estándar de $1$.

**Importancia:**

- **Igualdad de Escalas:** Evita que variables con magnitudes o unidades grandes (ej. ingresos anuales en miles de dólares) dominen indebidamente sobre variables con rangos pequeños (ej. años de educación de 1 a 16) durante el cálculo de gradientes o distancias.
- **Algoritmos Afectados:** Es indispensable para modelos de regresión lineal/logística con descenso del gradiente, máquinas de soporte vectorial (SVM), k-vecinos más cercanos (KNN) y redes neuronales, acelerando la convergencia y mejorando la estabilidad del modelo.

---

## 12. Prevención de la Fuga de Información (_Data Leakage_) en Train/Test Split

**Pregunta:**  
¿Cuál es la regla metodológica estricta al usar `train_test_split` y `StandardScaler` para garantizar que no exista fuga de información (_data leakage_) desde el conjunto de prueba hacia el conjunto de entrenamiento?

**Respuesta:**  
La regla fundamental e inviolable para evitar la fuga de información (_data leakage_) en el preprocesamiento de datos es:

1. **Dividir Antes de Estandarizar:** Separar primero el conjunto de datos en entrenamiento (`X_train`) y prueba (`X_test`) usando `train_test_split`.
2. **Calcular Parámetros Solo en Train (`fit` / `fit_transform`):** Ajustar el escalador (`scaler.fit()` o `scaler.fit_transform()`) **únicamente con `X_train`**. Esto garantiza que la media ($\mu$) y la desviación estándar ($\sigma$) calculadas provengan exclusivamente de los datos de entrenamiento.
3. **Aplicar Solo Transformación en Test (`transform`):** Transformar el conjunto de prueba (`X_test`) utilizando el método `scaler.transform()` con las estadísticas previamente aprendidas del conjunto de entrenamiento.