## 1. Inspección Inicial del Dataset (EDA)

- **Carga de Datos:** Se importaron las librerías esenciales (`pandas`, `numpy`) y se cargó el dataset clásico `adult.csv`.

- **Exploración de Estructura:** Se utilizaron funciones clave de pandas para entender las dimensiones y los tipos de datos:

  - `df.head()` para observar visualmente los registros.

  - `df.info()` para identificar tipos de datos (numéricos y categóricos) y la presencia inicial de valores nulos.

  - `df.describe()` para obtener estadísticas descriptivas rápidas de las columnas numéricas.

---
## 2. Preprocesamiento de Datos Categóricos

Las variables categóricas deben transformarse a formatos numéricos para que los modelos de Machine Learning puedan interpretarlas correctamente:

  

- **Tratamiento de Espacios y Valores Faltantes Ocultos:** Se detectó que valores faltantes estaban codificados implícitamente como espacios en blanco (`' '`) o signos de interrogación (`' ?'`). Se procedió a limpiar estos registros mediante el filtrado e indexación de pandas.

- **Sustitución Manual (Mapeo Binario):** Se transformó la variable binaria `sex` asignando valores deterministas (`' Male': 1`, `' Female': 0`). Se enfatizó la importancia de limpiar espacios en blanco previos en los strings antes del mapeo.

- **Label Encoding:** Se utilizó `LabelEncoder` de scikit-learn para transformar la variable `workclass`. Se incluyó una advertencia teórica crucial: *LabelEncoder no debe usarse en variables predictoras (X) sin orden jerárquico inherente*, ya que el modelo puede interpretar relaciones de orden inexistentes.

- **One-Hot Encoding (Dummies):** Para evitar el problema del orden jerárquico ficticio en variables categóricas nominales (como `race`), se aplicó One-Hot Encoding utilizando `pd.get_dummies()`, creando columnas binarias independientes para cada categoría.

- **Cat Codes:** Se exploró una alternativa rápida de codificación usando el tipo de dato `category` de pandas (`cat.codes`) para simplificar variables con alta cardinalidad como `relationship`, `marital-status` u `occupation`.

---
## 3. Preprocesamiento de Datos Numéricos y Tratamiento de NaN

- **Identificación de Nulos:** Con `df.isnull().sum()` se detectaron valores ausentes específicos en variables como `education-num`, `hours-per-week` y `age`.

- **Imputación Lógica Dirigida:**

  - Para `education-num` (que es una representación numérica de la categoría `education`), se calculó la media de cada categoría para mapear e imputar de forma precisa los valores faltantes sin perder la coherencia del dato.

  - Para `hours-per-week`, se rellenaron los nulos con valor `0` empleando `.fillna()`.

- **Discretización (Creación de Bins y Dummies):** Se agruparon las horas de trabajo semanales en rangos lógicos ("No trabaja", "Media jornada", "Jornada completa", etc.) utilizando `df.loc[]` y posteriormente se convirtieron en variables dummies.

- **Imputación Avanzada mediante Machine Learning (Random Forest):**

  - Para la variable `age` (que solo presentaba 1 valor nulo), se entrenó un modelo predictivo `RandomForestRegressor` usando como predictores variables relacionadas (`education-num`, `hours-per-week`, `relationship`).

  - El valor estimado por el modelo fue imputado directamente en el registro faltante de forma dinámica.

---

## 4. Estandarización y Partición del Dataset

Utilizando un segundo dataset de ejemplo (`load_wine`), se ilustró la importancia del escalado de variables:

- **¿Por qué estandarizar?:** Evita que algoritmos basados en distancias (como KNN, SVM) o varianza (PCA) prioricen variables con rangos numéricos más grandes.

- **División de Datos (Train/Test Split):** Se dividió el dataset en entrenamiento ($70\%$) y test ($30\%$) utilizando `train_test_split` para garantizar una evaluación sin sesgos.

- **Buenas Prácticas en el Escalado (StandardScaler):**

  - Es fundamental ajustar (`fit`) el escalador **únicamente con los datos de entrenamiento** para evitar la fuga de información (*data leakage*).

  - Posteriormente, se aplica la transformación (`transform`) tanto al conjunto de entrenamiento como al de test utilizando los parámetros (media y desviación estándar) obtenidos en el paso anterior.