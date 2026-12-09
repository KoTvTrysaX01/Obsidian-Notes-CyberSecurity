## 1. Mismo Espacio Vectorial (Feature Selection)

Consiste en seleccionar un subconjunto de las variables originales sin alterar sus valores.
### A. Método de Filtrado (Filter Methods)

Evalúa la relevancia de las variables de forma independiente al modelo utilizando métricas estadísticas.

- **Correlación (Pearson / Spearman):** Identifica relaciones lineales o monótonas.
    - Se filtran características con baja correlación respecto a la variable objetivo (ej. |r|<0.5).
    - Se elimina la colinealidad (alta correlación entre variables predictoras), descartando la que tenga menor impacto en el _target_ (ej. descarte de `RM` en favor de `LSTAT`).

### B. Método Wrapper (Wrapper Methods)

Utiliza un algoritmo de ML para evaluar combinaciones de variables de forma iterativa.

- **Backward Elimination:** Comienza con todas las variables y elimina secuencialmente las menos significativas (usando criterios como un p-valor>0.05 en regresión OLS) hasta que solo quedan variables significativas.
- **Forward Selection:** Inicia sin variables y añade paso a paso las que mejoran significativamente el modelo.
- **Recursive Feature Elimination (RFE):** Algoritmo iterativo rápido que ajusta un modelo y elimina las variables menos importantes según un _ranking_ o ponderación interna hasta alcanzar el número óptimo de características.

### C. Métodos Embebidos (Embedded Methods)

La selección de variables ocurre de forma intrínseca durante el entrenamiento del propio modelo.

- **Lasso (Regularización L1):** Puede penalizar los coeficientes de las variables menos importantes hasta hacerlos exactamente cero, realizando una selección efectiva de características.
- **Ridge (Regularización L2):** Penaliza los coeficientes reduciendo su magnitud pero sin llegar a hacerlos cero (mantiene todas las variables).

---

## 2. Nuevo Espacio Vectorial (Feature Extraction)

Transforma los datos originales proyectándolos en un espacio de menor dimensión compuesto por nuevas variables sintéticas (combinaciones de las originales).

_Nota previa crucial:_ Requiere **Estandarización** (`StandardScaler`) antes de su aplicación para evitar sesgos debido a diferencias de escala.

### A. PCA (Principal Component Analysis - No Supervisado)

- **Objetivo:** Encontrar las direcciones (componentes principales) de máxima varianza en los datos.
- **Características:** Ignora las etiquetas de clase. Las componentes son ortogonales (perpendiculares) y se ordenan por su varianza explicada. Se suele retener el número de componentes que expliquen aproximadamente el 90% de la varianza total. Se pierde la interpretabilidad directa de las variables.

### B. LDA (Linear Discriminant Analysis - Supervisado)

- **Objetivo:** Maximizar la distancia entre las medias de diferentes clases y minimizar la dispersión interna de cada clase.
- **Características:** Requiere etiquetas de clase. Funciona tanto como método de reducción de dimensionalidad como clasificador lineal, proyectando los datos en un espacio óptimo para la separación de clases.