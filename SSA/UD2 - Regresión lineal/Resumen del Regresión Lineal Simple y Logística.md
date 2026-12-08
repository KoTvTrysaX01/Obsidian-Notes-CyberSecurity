1. Regresión Lineal Simple (Descenso del Gradiente)
La regresión lineal es una aproximación estadística para modelar la relación entre una variable dependiente ($y$) y una o más variables independientes ($x$).
Definimos la relación lineal de la forma:
$$\hat{y} = mx + b$$
$m$ (Pendiente): Indica cuánto aumenta o disminuye $y$ por cada unidad que incrementa $x$.
$b$ (Corte con el eje y): El punto donde la recta cruza el eje vertical cuando $x = 0$.

---

2. Función de Coste (Loss Function)
El coste mide el error de la recta de regresión respecto a los datos reales. Para un punto $(x_i, y_i)$, el error de predicción es:
$$e_i = y_i - \hat{y}_i = y_i - (mx_i + b)$$
Métricas Comunes:
Error Cuadrático Medio (MSE): Convierte los errores en positivos elevándolos al cuadrado y calcula su media.
$$MSE = rac{1}{n}\sum_{i=1}^n (y_i - (mx_i + b))^2$$
Suma de Residuos al Cuadrado (RSS/OLS): Similar al MSE pero sin dividir por $n$.
$$RSS = \sum_{i=1}^n (y_i - (mx_i + b))^2$$
---
3. Descenso del Gradiente (Gradient Descent)
Es un algoritmo de optimización iterativo que busca minimizar la función de coste dando pasos proporcionales al gradiente (derivada parcial) de la función en el punto actual.
Algoritmo Paso a Paso:
Inicialización: Definir $m$ y $b$ con valores iniciales (por ejemplo, 0) y establecer el ratio de aprendizaje $L$ (ej. $0.00001$).
Calcular Derivadas Parciales (Gradientes):
$$D_m = rac{-2}{n}\sum_{i=1}^n x_i(y_i - \hat{y}i)$$
$$D_b = rac{-2}{n}\sum{i=1}^n (y_i - \hat{y}_i)$$
Actualizar Parámetros:
$$m = m - L \cdot D_m$$
$$b = b - L \cdot D_b$$
Repetir hasta converger al mínimo global de la función de coste.

---
4. Coeficiente de Determinación $R^2$
Refleja la bondad de ajuste del modelo (qué tan bien se adapta a los datos reales). Oscila entre 0 y 1.
$$R^2 = rac{\sum_{i=1}^n (\hat{y}i - ar{y})^2}{\sum{i=1}^n (y_i - ar{y})^2}$$
Donde $ar{y}$ es la media de los valores reales.

---
5. Regresión Polinómica
Cuando los datos siguen una trayectoria curva, un modelo lineal no es suficiente. Añadimos términos polinómicos para ajustar curvas:
$$y = w_0 + w_1x + w_2x^2 + \dots + w_nx^n$$
Overfitting (Sobreajuste):
Aumentar excesivamente el grado del polinomio puede hacer que el modelo memorice el ruido del dataset de entrenamiento en lugar de generalizar, disminuyendo su precisión con datos nuevos.

---
6. Descenso del Gradiente Estocástico (SGD) y por Minilotes
Batch Gradient Descent (GD Tradicional): Usa todo el dataset para calcular el gradiente en cada iteración. Puede ser extremadamente lento con Big Data.
Stochastic Gradient Descent (SGD): Utiliza un único ejemplo aleatorio por iteración. Es mucho más rápido, pero su camino hacia el mínimo es errático.
Mini-batch SGD: Equilibrio ideal. Utiliza pequeños subconjuntos aleatorios de datos (ej. entre 10 y 1000 muestras) por iteración para reducir la inconsistencia del SGD manteniendo la velocidad.

---
7. Regresión Lineal Múltiple
Modela situaciones con múltiples variables independientes:
$$\hat{y} = w_0 + w_1x_1 + w_2x_2 + \dots + w_nx_n$$
Vectorialmente:
$$\hat{y} = W^T X$$
---
8. Regresión Logística
Se utiliza para problemas de clasificación (generalmente binaria). Pasa el resultado de la regresión lineal a través de una función de activación sigmoide para transformarlo en una probabilidad entre 0 y 1.
Función Sigmoide:
$$F(x) = rac{1}{1 + e^{-x}}$$
Si el resultado es $> 0.5$, se clasifica en la Clase 1 (ej. Masculino); de lo contrario, en la Clase 0 (ej. Femenino).
Métricas para Clasificación:
Exactitud (Accuracy): Mide el porcentaje total de predicciones correctas.
$$	ext{Accuracy} = rac{	ext{Predicciones Correctas}}{	ext{Total de Datos}}$$