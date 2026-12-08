![[Pasted image 20261207230003.png]]
La regresión lineal es una aproximación lineal para modelar la relación entre una variable dependiente (y) de una o más variables independientes (X).
La formula: **y = mx + b**
**m** es la pendiente de la recta. Es decir, cuánto aumenta _y_ al aumentar _x_.
**b** es el punto de corte de la recta en el eje y.
![[Pasted image 20261207230131.png]]

### DataFrame (df)
Un **DataFrame** es una estructura de datos bidimensional (con filas y columnas), muy similar a una tabla de base de datos SQL o a una hoja de cálculo de Excel.

```py
y_pred = m*x + b # Manual --- y_pred = reg.predict(x) # Scikit-Learn
plt.figure(figsize=(12,9))
plt.scatter(x, y)
plt.plot([min(x), max(x)], [min(y_pred), max(y_pred)], color='red')  # Línea de regresión
plt.show()
```
![[Pasted image 20261207232122.png]]
## Regresión polinómica
En ocasiones la distribución de los puntos no se ajusta a una recta sino a una curva. En estos es imposible ajustar una recta de regresión, pero basta con crear un polinomio de grado 2, 3, etc… para conseguir un mejor ajuste.
![[Pasted image 20261207233006.png]]

$y = w_0 + w_1 x^2 + w_2 x$

```py
# generando un conjunto de datos aleatorio que se ajuste a una curva
n = 100
# np.random.rand genera un número aleatorio correspondiente a una distribuación
# normal de media =0 y desviación típica = 1
x = 6 * np.random.rand(n, 1) - 3
x_sorted = np.sort(x, axis=0)
y = 0.5 * x_sorted**2 + x_sorted + 2 + np.random.randn(n, 1) # randn -> normal distribution

plt.figure(figsize=(12,9))
plt.scatter(x_sorted, y)
plt.plot(x_sorted, y_pred, c='r')
```
![[Pasted image 20261207233421.png]]

## Descenso del gradiente estocástico
En el descenso de gradientes, el lote es la totalidad de ejemplos que usamos para calcular el gradiente en cada iteración. Hasta ahora, hemos supuesto que el lote era el conjunto de datos completo. Al trabajar a la escala de Big Data, los conjuntos de datos suelen tener miles de millones o incluso cientos de miles de millones de ejemplos. Además, los conjuntos de datos de Big Data con frecuencia contienen inmensas cantidades de atributos. En consecuencia, un lote puede ser enorme. Un lote muy grande puede causar que incluso una sola iteración tome un tiempo muy prolongado para calcularse.
![[Pasted image 20261207233454.png]]