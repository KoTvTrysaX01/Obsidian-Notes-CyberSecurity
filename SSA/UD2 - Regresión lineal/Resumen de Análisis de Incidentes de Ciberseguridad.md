## 1. El Modelo y su Ecuación
El modelo matemático obtenido para predecir el número de incidentes es el siguiente:
$\text{Incidentes} = 1.4162 + (0.0578 \times \text{Tráfico_MB}) + (0.2897 \times \text{Usuarios})$
Desglose de Parámetros:
* Intercepto (β₀ = 1.4162): Representa el número base estimado de incidentes si el tráfico y los usuarios fueran iguales a cero.
* Coeficiente Tráfico (β₁ = 0.0578): Por cada megabyte (MB) adicional de tráfico de red, los incidentes aumentan en promedio en 0.0578.
* Coeficiente Usuarios (β₂ = 0.2897): Por cada usuario activo adicional en el sistema, los incidentes aumentan en promedio en 0.2897.
## 2. Evaluación de Capacidad Predictiva
* Error Cuadrático Medio (MSE) = 100.2432: Mide la dispersión promedio de los errores al cuadrado.
* Coeficiente de Determinación ($R^2$) = 0.7429: Este valor nos indica que el 74.29% de la variabilidad observada en los incidentes se explica directamente a través de las variables Tráfico_MB y Usuarios. Es un ajuste sólido y estadísticamente significativo.
## 3. Discusión y Análisis de Influencia (¿Cuál influye más?)
A primera vista, al comparar directamente los coeficientes numéricos:
* Coeficiente de Usuarios (0.2897) es casi 5 veces mayor que el de Tráfico_MB (0.0578).

La importancia del contexto y la escala:
* A nivel unitario: Un solo usuario tiene un impacto directo mayor en el incremento marginal de incidentes en comparación con un solo MB de tráfico de red.
* A nivel de volumen práctico: En entornos reales, la escala del tráfico de datos (que fácilmente se mide en miles o millones de megabytes) supera ampliamente al número absoluto de usuarios. Por ende, el tráfico total acumulado suele ser la variable con el peso más determinante en el volumen neto y la escala final de los incidentes observados.
## 4. Ejemplo Práctico de Predicción
Al aplicar el modelo para un escenario típico con 600 MB de tráfico y 60 usuarios:
* Incidentes Estimados: 53.49
