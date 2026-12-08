### 1. Carga y Fusión de Datos

- **Lectura**: Se cargaron los conjuntos de datos de entrenamiento (`train.csv`) y prueba (`test.csv`) usando pandas.
- **Fusión**: Se concatenaron ambos conjuntos en un único DataFrame (`df`) mediante `pd.concat` para realizar un preprocesamiento homogéneo sobre todas las muestras.
### 2. Tratamiento de Variables Categóricas

- **Sexo (`Sex`)**: Se transformó de valores de texto (`'female'`, `'male'`) a valores numéricos binarios (`1`, `0`).
- **Ticket (`Ticket`)**: Se simplificó extrayendo únicamente el primer carácter de cada ticket y posteriormente se aplicó una codificación por etiquetas (`cat.codes`) para discretizarlo en categorías numéricas.
- **Cabina (`Cabin`)**: Debido al alto volumen de valores nulos (1014 de 1309 registros), se decidió eliminar por completo esta columna para evitar ruido en los modelos.
- **Puerto de Embarque (`Embarked`)**:
    - Se imputaron los 2 valores faltantes utilizando la moda (el valor más común, `'S'`).
    - Se convirtió la variable categórica a códigos numéricos discretos (`0, 1, 2`).

### 3. Ingeniería de Características a partir del Nombre

- **Título (`Title`)**: Extrajimos el título (ej. _Mr, Mrs, Miss, Master, Dr_) de la columna `Name`.
- **Agrupación de Títulos**: Se agruparon títulos poco comunes en categorías generales (`Officer`, `Royalty`, `Mrs`, `Miss`, `Master`, `Mr`) y se mapearon a valores numéricos (0 a 5).
- **Eliminación de la columna original**: Una vez extraída la información relevante, se eliminó la columna `Name`.

### 4. Tratamiento de Variables Numéricas e Imputación Avanzada

- **Tarifa (`Fare`)**:
    - Se identificó un único valor nulo.
    - En lugar de usar una media simple general, se calculó la **mediana** de la tarifa para pasajeros que compartían las mismas características clave (`Ticket`, `Pclass`, `Embarked`), resultando en un valor de `8.05` con el cual se rellenó el vacío.
    - Se crearon rangos con la función `pd.qcut` para agrupar las tarifas en 5 contenedores equitativos (`Fare-bin`).
- **Identificador (`PassengerId`)**: Se eliminó del DataFrame de entrenamiento al no aportar valor predictivo.
- **Edad (`Age`) (Imputación con Machine Learning)**:
    - Con 263 valores faltantes, se entrenó un modelo de regresión de **Bosques Aleatorios (`RandomForestRegressor`)** utilizando las columnas `Title`, `Fare` y `SibSp` como predictores para estimar las edades ausentes con mayor precisión que una simple media general.
    - Se reemplazaron los valores nulos con las predicciones del modelo.
    - Se discretizó la edad en 3 rangos representativos (`Age-bin`): Jóvenes (0-16 años), Adultos Jóvenes (17-32 años) y Adultos mayores de 32 años.

### 5. Creación de Variables de Estructura Familiar (Dummies)

- Se calculó el tamaño de la familia (`FamilySize = Parch + SibSp + 1`).
- A partir de este tamaño, se crearon variables indicadoras binarias (One-Hot Encoding manual) para caracterizar la situación del pasajero en el barco:
    - `Singleton` (Viaja solo)
    - `SmallFamily` (Familia de 2 a 3 miembros)
    - `MediumFamily` (Familia de 4 miembros)
    - `LargeFamily` (Familia de 5 o más miembros)

---

**Resultado Final:** El dataset se encuentra completamente limpio, sin valores nulos, y con todas sus variables transformadas a formato numérico, listo para ser utilizado en algoritmos de aprendizaje automático.