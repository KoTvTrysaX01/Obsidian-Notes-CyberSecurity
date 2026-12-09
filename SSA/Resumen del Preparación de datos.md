### 1. Análisis Exploratorio de Datos (EDA)

- **Exploración Inicial**: Se cargaron los datos utilizando `pandas` y se evaluó su estructura con `df.head()`, `df.info()` y `df.describe()`.
- **Reportes Automáticos**: Se introdujo la herramienta **DataPrep** (`create_report`) como alternativa ágil para generar reportes interactivos de calidad sobre las variables.
### 2. Tratamiento de Variables Categóricas

- **Sustitución Manual**: Se transformó la variable binaria `sex` eliminando espacios en blanco de los strings (`' Male'` / `' Female'`) y asignando valores binarios `1` y `0`.
- **Limpieza de Valores Nulos/Faltantes Representados por Caracteres**: Se identificaron valores como `' '` o `'?'` en columnas como `workclass` y `race` para posteriormente eliminar esas filas (representando un porcentaje menor al 5% del total).
- **Codificación de Categorías**:
    - **LabelEncoder**: Utilizado en `workclass`, transformando los niveles en números enteros.
    - **One-Hot Encoding (`get_dummies`)**: Aplicado a la variable `race` para evitar imponer una jerarquía artificial u orden numérico inexistente.
    - **Codificación por Códigos de Categoría (`cat.codes`)**: Método eficiente de pandas aplicado a variables con alta cardinalidad como `relationship`, `marital-status`, `occupation`, `native-country` y `gains`.

### 3. Tratamiento de Variables Numéricas y Datos Faltantes (Imputación)

- **Relaciones Lógicas**: Para la variable `education-num`, se calculó la media agrupada por el nivel de estudios `education` para rellenar de forma coherente los valores ausentes.
- **Imputación Simple**: En `hours-per-week` se rellenaron los nulos con `0` temporalmente.
- **Agrupación en Bins (Contenedores)**: La variable continua `hours-per-week` se discretizó en categorías ordenadas (desde inactividad hasta jornada completa superior) y posteriormente se expandió mediante variables dummy.
- **Imputación Avanzada con Machine Learning**: Se utilizó un modelo de **RandomForestRegressor** para predecir el valor faltante en la variable `age` basándose en otras características numéricas (`education-num`, `hours-per-week`, `relationship`).

### 4. Estandarización y División de Datos

- **División Train/Test**: El conjunto de datos (ejemplificado con `wine`) se dividió mediante `train_test_split` en un 70% para entrenamiento y 30% para test.
- **Estandarización (Z-score)**: Se aplicó `StandardScaler` de scikit-learn para transformar las variables numéricas de manera que tengan media 0 y desviación estándar 1.
- **Buenas Prácticas**: Se destacó la regla crítica de **ajustar el escalador (`fit` / `fit_transform`) únicamente con el conjunto de entrenamiento** y posteriormente aplicar la transformación (`transform`) a ambos conjuntos, evitando así la fuga de información (_data leakage_) desde el conjunto de prueba.