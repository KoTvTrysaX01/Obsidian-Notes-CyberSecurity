
## Boston Dataset

```py
# define the data/predictors as the pre-set feature names
df = pd.DataFrame(data.data, columns=data.feature_names)

# Put the target (housing value -- MEDV) in another DataFrame
target = pd.DataFrame(data.target, columns=["MEDV"])

from sklearn.linear_model import LinearRegression
# Crear el objeto del modelo de Regresión Lineal
model = LinearRegression()

# Entrenar el modelo con los datos X e y
model.fit(X, y)

# Datos para la predicción según las especificaciones (edad modificada a 23.5)
datos_vivienda = [[0.03731, 0.0, 7.07, 0.0, 0.469, 6.421, 23.5, 4.9671, 2.0, 242.0, 17.8, 396.90, 9.14]]

# Creamos el DataFrame usando exactamente las mismas columnas que el conjunto de entrenamiento original
input_df = pd.DataFrame(datos_vivienda, columns=df.columns)

# Realizamos la predicción con el modelo entrenado con DataFrames
prediccion = model_df.predict(input_df)
```


## Relación tráfico incidentes

```py
# Definimos las variables independientes (x) y la dependiente (y)
X = df[['Tráfico_MB', 'Usuarios']]
y = df['Incidentes']

```