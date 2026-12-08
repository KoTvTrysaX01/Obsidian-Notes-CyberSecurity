
### Pregunta 1: Propósito de la Elevación al Cuadrado en el Error Cuadrático Medio (MSE)

**¿Cuál es la razón matemática y conceptual por la que la función de coste del Error Cuadrático Medio (MSE) eleva al cuadrado las diferencias entre los valores reales ($y_i$) y las predicciones ($\hat{y}_i$)?**

- **Respuesta Correcta:**  
    Elevar al cuadrado las diferencias asegura que todos los errores resulten en valores positivos (evitando que los errores positivos y negativos se cancelen entre sí) y penaliza con mayor gravedad las desviaciones o errores grandes.

---

### Pregunta 2: Expresión Matemática del Gradiente del MSE respecto al Peso

**Para un modelo de regresión lineal simple con predicción $\hat{y}_i = wx_i + b$ y función de pérdida MSE sobre $n$ muestras, ¿cuál es la expresión analítica exacta del gradiente respecto al peso $w$?**

- **Respuesta Correcta:**  
    $$\frac{\partial L}{\partial w} = \frac{2}{n} \sum_{i=1}^n (w x_i + b - y_i) \cdot x_i \quad \text{o equivalentemente} \quad D_m = \frac{-2}{n} \sum_{i=1}^n x_i (y_i - \hat{y}_i)$$
---
## Sección II: Algoritmos de Optimización y Variantes

### Pregunta 4: Justificación del Signo Menos en la Regla de Actualización del Gradiente

**En la ecuación de actualización del descenso del gradiente $w_{\text{nuevo}} = w_{\text{actual}} - \alpha \frac{\partial L}{\partial w}$, ¿por qué se resta el producto de la tasa de aprendizaje por el gradiente?**

- **Respuesta Correcta:**  
    La derivada parcial (gradiente) apunta en la dirección de máximo crecimiento de la función de coste. Por lo tanto, restar el gradiente desplaza el parámetro en el sentido opuesto, es decir, en la dirección de mayor descenso hacia el mínimo global.
- **Explicación Detallada:**  
    Geométricamente, el gradiente representa la pendiente del error en el punto actual. Si la derivada $\frac{\partial L}{\partial w}$ es positiva, significa que aumentar $w$ incrementará el error; restar un valor positivo disminuye $w$. Por el contrario, si la derivada es negativa, el error disminuye al aumentar $w$; restar un valor negativo (sumar) incrementa $w$. En ambos casos, el signo negativo garantiza que el ajuste se dirija siempre al fondo del "valle" del error.

---

### Pregunta 5: Comparativa de las Variantes del Descenso del Gradiente

**¿Cuáles son las características operativas y los compromisos computacionales de Batch GD, Stochastic GD (SGD) y Mini-Batch GD?**

- **Respuesta Correcta:**  
    | Variante | Tamaño de Lote (Batch) | Ventajas | Desventajas | | :--- | :--- | :--- | :--- | | **Batch Gradient Descent** | Todo el dataset completo | Gradiente exacto y convergencia estable. | Impracticable en Big Data por alta demanda de memoria y lentitud por iteración. | | **Stochastic Gradient Descent (SGD)** | 1 solo ejemplo aleatorio | Cálculo computacionalmente ultrarrápido por paso. | Trayectoria de convergencia errática y ruidosa debido a la variabilidad individual. | | **Mini-Batch Gradient Descent** | Pequeños lotes (ej. 32 a 4096) | Equilibrio óptimo entre estabilidad del gradiente y aceleración por hardware (GPUs). | Requiere ajustar el hiperparámetro del tamaño de lote. |
    
- **Explicación Detallada:**  
    Batch GD procesa todo el conjunto de datos antes de hacer una sola actualización, lo que resulta prohibitivo para grandes volúmenes de datos. SGD puro evalúa muestra por muestra, acelerando el ciclo pero introduciendo fluctuaciones severas. Mini-Batch GD es el estándar de la industria (utilizado en el entrenamiento de redes profundas), ya que aprovecha la computación vectorial paralela de las GPUs reduciendo la variabilidad del gradiente.
    

---

### Pregunta 6: Inestabilidades en el Entrenamiento y Diagnóstico de Pérdidas `NaN`

**Si durante las primeras iteraciones del entrenamiento de un modelo la función de pérdida arroja `NaN` o crece de forma descontrolada hacia el infinito, ¿qué factores causan esta inestabilidad y cómo se corrigen?**

- **Respuesta Correcta:**  
    El problema es provocado por una tasa de aprendizaje ($\alpha$) excesivamente alta o por la acumulación desmedida de gradientes (gradientes explosivos). Se soluciona reduciendo la tasa de aprendizaje inicial, implementando un esquema de calentamiento (_warmup_), aplicando recorte de gradientes (_gradient clipping_) o asegurando la limpieza de gradientes (`optimizer.zero_grad()`).
- **Explicación Detallada:**  
    Cuando la tasa de aprendizaje es demasiado grande, los pasos de actualización "sobrepasan" el mínimo de la función de coste y saltan hacia regiones de mayor error en cada iteración, provocando divergencia. En arquitecturas profundas, los gradientes pueden multiplicarse sucesivamente hasta superar los límites de representación numérica (dando lugar a `Overflow` o `NaN`). El recorte de gradientes limita la norma máxima del vector de gradiente, y el _warmup_ incrementa la tasa gradualmente desde cero para estabilizar los primeros pasos de optimización.

---

## Sección III: Evaluación del Modelo y Extensiones

### Pregunta 7: Interpretación del Coeficiente de Determinación ($R^2$)

**Un modelo de regresión lineal obtiene un Coeficiente de Determinación $R^2 = 0.88$. ¿Qué expresa conceptualmente este indicador cuantitativo?**

- **Respuesta Correcta:**  
    Indica la bondad de ajuste del modelo, señalando que el 88% de la variabilidad observada en la variable dependiente ($y$) es explicada por las variables independientes ($x$) integradas en el modelo.
- **Explicación Detallada:**  
    El coeficiente $R^2$ evalúa la proporción de la varianza total de los datos reales que logra capturar la recta de regresión en comparación con un modelo nulo simple basado únicamente en la media ($\bar{y}$): $$R^2 = \frac{\sum_{i=1}^n (\hat{y}_i - \bar{y})^2}{\sum_{i=1}^n (y_i - \bar{y})^2}$$ Un valor de $0.88$ significa que el modelo reduce en un 88% el error cuadrático con respecto al uso de la media simple, manteniendo solo un 12% de varianza no explicada o residuo.

---

### Pregunta 8: Regresión Polinómica y el Riesgo de Sobreajuste (Overfitting)

**¿Qué sucede cuando se incrementa de forma excesiva el grado polinómico en un modelo de regresión ($y = w_0 + w_1x + w_2x^2 + \dots + w_n x^n$)?**

- **Respuesta Correcta:**  
    El modelo adquiere demasiada capacidad de flexibilidad y termina memorizando el ruido específico del conjunto de entrenamiento en lugar de aprender la tendencia subyacente, provocando sobreajuste (_overfitting_) y perdiendo capacidad de generalización en datos nuevos.
- **Explicación Detallada:**  
    A medida que aumenta el grado $n$ del polinomio, el modelo puede trazar curvas sumamente complejas que pasan exactamente por todos los puntos de entrenamiento. Aunque el error de entrenamiento disminuye drásticamente a cero, la curva oscila violentamente entre los datos. Ante datos de prueba no vistos anteriormente, el error se dispara debido a que la función aprendió el ruido aleatorio y no el patrón físico o estadístico real.

---

### Pregunta 9: Formulación Vectorial de la Regresión Lineal Múltiple

**En presencia de múltiples variables independientes ($x_1, x_2, \dots, x_k$), ¿cómo se expresa vectorialmente la predicción del modelo y qué representan sus componentes?**

- **Respuesta Correcta:**  
    $$\hat{y} = W^T X \quad \text{o con sesgo explícito} \quad \hat{y} = W^T X + b = w_0 + w_1 x_1 + w_2 x_2 + \dots + w_k x_k$$
- **Explicación Detallada:**  
    En lugar de calcular término a término cada multiplicación, la regresión lineal múltiple agrupa los pesos en un vector columna $W = [w_1, w_2, \dots, w_k]^T$ y las características en un vector de entradas $X = [x_1, x_2, \dots, x_k]^T$. El producto escalar $W^T X$ realiza la suma ponderada de todas las variables en una sola operación algebraica matricial eficiente, esencial para el procesamiento rápido mediante librerías vectoriales.

---

## Sección IV: Regresión Logística y Conexión con Deep Learning / LLMs

### Pregunta 10: Clasificación Binaria mediante la Función Sigmoide

**¿De qué manera la Regresión Logística adapta el modelo lineal para resolver problemas de clasificación binaria y cuál es el rol de la función Sigmoide?**

- **Respuesta Correcta:**  
    La regresión logística toma la salida continua de la ecuación lineal ($z = w \cdot x + b$) y la transforma a través de la función de activación Sigmoide $F(z) = \frac{1}{1 + e^{-z}}$, acotando el valor en un rango continuo entre 0 y 1 interpretado como probabilidad.
- **Explicación Detallada:**  
    La función Sigmoide se expresa como: $$\sigma(z) = \frac{1}{1 + e^{-z}}$$ Cuando $z \to +\infty$, $\sigma(z) \to 1$; cuando $z \to -\infty$, $\sigma(z) \to 0$. Si la probabilidad calculada supera un umbral estipulado (típicamente $0.5$), el ejemplo se clasifica en la Clase 1; de lo contrario, se asigna a la Clase 0. Esto permite pasar de la predicción de valores continuos a la toma de decisiones discretas.

---

### Pregunta 11: Distinción entre Retropropagación (_Backpropagation_) y Descenso del Gradiente

**¿Cuál es la relación conceptual y la diferencia fundamental entre el algoritmo de Retropropagación y el Descenso del Gradiente?**

- **Respuesta Correcta:**  
    **Backpropagation** es el método algorítmico basado en la regla de la cadena que calcula eficientemente las derivadas parciales (gradientes) de la pérdida respecto a cada parámetro; **Descenso del Gradiente** es la regla de optimización que utiliza dichos gradientes calculados para actualizar los pesos numéricamente.
- **Explicación Detallada:**  
    A menudo se confunden como un solo concepto, pero cumplen funciones complementarias en una red neuronal:
    1. _Fase de Retropropagación:_ Fluye desde la capa de salida hacia las capas de entrada calculando $\frac{\partial L}{\partial w_i}$ para cada capa mediante diferenciación automática.
    2. _Fase de Optimización:_ El algoritmo de Descenso del Gradiente (o sus variantes adaptativas) toma los valores de $\frac{\partial L}{\partial w_i}$ y ejecuta el paso de ajuste $w_i \leftarrow w_i - \alpha \frac{\partial L}{\partial w_i}$.

---

### Pregunta 12: Integración en la Arquitectura Transformer y Optimizadores Modernos (AdamW)

**¿Cómo se conectan los principios elementales de la regresión lineal y el descenso del gradiente con el entrenamiento de Grandes Modelos de Lenguaje (LLMs)?**

- **Respuesta Correcta:**  
    La regresión lineal constituye el bloque matemático equivalente a una neurona artificial con combinación lineal. En los LLMs, miles de millones de estas operaciones lineales se organizan en bloques de atención y capas densas dentro de arquitecturas Transformer, donde el descenso del gradiente con optimizadores adaptativos (como AdamW) y esquemas de decaimiento (_cosine decay_) optimiza los parámetros de todo el modelo.
- **Explicación Detallada:**  
    Cada capa lineal en un Transformer ejecuta transformaciones matriciales de la forma $Y = X W + b$. El entrenamiento de modelos con cientos de miles de millones de parámetros se fundamenta en los mismos principios explicados:
    - Optimizadores como **AdamW** extienden el descenso del gradiente incorporando estimaciones de primer orden (momento) y segundo orden (variancia no centrada) para adaptar el paso a cada parámetro de forma independiente.
    - El uso de **Mini-batch GD** emparejado con aceleración en clusters de GPUs permite procesar billones de tokens de texto, demostrando que la optimización de LLMs es la escala masiva de la regresión y el gradiente clásicos.