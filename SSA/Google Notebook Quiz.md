
1. En el modelo de regresión lineal simple representado por y^​=wx+b, ¿cuál es la función primordial del término de sesgo (*bias*, b)?
2. 
Permite que la recta de predicción no esté obligada a pasar por el origen (0, 0), otorgando un punto de partida independiente de la entrada _x_
El término _b_ desplaza la recta verticalmente para ajustarla mejor a los datos cuando la entrada _x_ es igual a cero.

2. En la función de pérdida del Error Cuadrático Medio (MSE=n1​∑i=1n​(yi​−y^​i​)2), ¿cuál es el motivo principal para elevar al cuadrado la diferencia entre el valor real y la predicción?

Evita que los errores positivos y negativo se cancelen mutuamente al sumarse y penaliza con mayor con mayor severidad los errores grandes

La potencia cuadrada convierte todas las desviaciones en valores positivos y asigna un costo desproporcionadamente mayor a las desviaciones lejanas o atípicas

3. Durante el entrenamiento mediante descenso del gradiente, ¿qué consecuencia directa produce la elección de una tasa de aprendizaje (η o α) excesivamente grande?

Los pasos de actualización sobrepasan el mínimo, provocando que la pérdida oscile o incluso explote/diverja.

Un tamaño de paso muy grande hace que el ajuste supere el punto óptimo en cada iteración, alejándose progresivamente del mínimo.

4. Para un modelo de regresión lineal simple con función de pérdida MSE, ¿cuál es la expresión correcta para el gradiente de la pérdida respecto al peso w sobre n ejemplos?

$\frac{\partial L}{\partial w} = \frac{2}{n} \sum_{i=1}^{n} (w x_i + b - y_i) \cdot x_i$

Al aplicar la regla de la cadena a la pérdida cuadrática, el error de predicción se multiplica por la entrada $x_i$ correspondiente y se promedia sobre las muestras.

5. Con respecto a las tres variantes clásicas del descenso del gradiente (Batch, Estocástico y Mini-Batch), ¿cuáles de las siguientes declaraciones caracterizan adecuadamente su funcionamiento?

* Stochastic Gradient Descent (SGD puro) actualiza los pesos tras evaluar cada ejemplo individual, lo que genera una trayectoria muy ruidosa hacia el mínimo.
* Procesar un solo ejemplo a la vez reduce drásticamente el costo computacional por paso pero introduce fluctuaciones constantes por variaciones individuales.

* Mini-batch Gradient Descent utiliza pequeños grupos de datos (ej. 32 a 4096 ejemplos) para balancear la estabilidad del gradiente y el aprovechamiento del paralelismo en GPUs.
* Esta variante es la opción estándar en aprendizaje profundo porque mitiga el ruido de SGD puro sin el altísimo costo de memoria del Batch completo.

* Batch Gradient Descent calcula el gradiente exacto acumulando el error de todo el conjunto de datos antes de realizar una sola actualización de parámetros.
* El enfoque Batch realiza un paso preciso y suave en la dirección descendente utilizando la totalidad del dataset por iteración.

 6. Un modelo tiene un peso w=0.0, un sesgo b=0.0 y una tasa de aprendizaje η=0.01. Para un ejemplo con entrada x=2 y etiqueta y=3, utilizando la pérdida cuadrática para una muestra L=(wx+b−y)2, ¿cuáles son los nuevos valores de w y b tras un paso de descenso del gradiente?

$w = 0.12$ y $b = 0.06$

La predicción es $0$, el error es $-3$, los gradientes son $\frac{\partial L}{\partial w} = 2(-3)(2) = -12$ y $\frac{\partial L}{\partial b} = 2(-3) = -6$; la actualización resta $\eta \cdot gradiente$ resultando en $w = 0 - 0.01(-12) = 0.12$ y $b = 0 - 0.01(-6) = 0.06$.

7. Al entrenar un modelo con descenso del gradiente, ¿cuál es el beneficio principal de normalizar las características de entrada para que estén en escalas similares?

Evita la formación de valles estrechos y alargados en la superficie de pérdida, permitiendo que las actualizaciones avancen directamente al mínimo sin zigzaguar.

Características en escalas desiguales crean contornos elípticos distorsionados donde los gradientes apuntan transversalmente en lugar de ir hacia el centro.

8. En el entrenamiento de Grandes Modelos de Lenguaje (LLMs) con arquitecturas Transformer, ¿qué características hacen que optimizadores como AdamW y esquemas como el *warmup* sean los estándares utilizados?

* Combinar AdamW con decaimiento coseno (*cosine decay*) permite realizar pasos grandes al principio y refinar los parámetros suavemente hacia el final.
* Los esquemas de decaimiento ajustan progresivamente la tasa de aprendizaje para facilitar la exploración inicial y la convergencia final.

* El *warmup* incrementa la tasa de aprendizaje desde valores cercanos a cero al inicio para prevenir inestabilidades mientras se estabilizan las estadísticas de Adam.
* Durante los primeros pasos de entrenamiento, las estimaciones del primer y segundo momento en Adam son poco confiables y pueden desestabilizar los pesos sin un inicio suave.

* AdamW desacopla la caída de pesos (*weight decay*) de la actualización basada en momentos adaptativos, aplicando la regularización de forma uniforme.
* El desacoplamiento evita que la escala adaptativa del gradiente debilite o distorsione la penalización sobre la magnitud de los pesos

9. ¿Cuál es la relación y diferencia fundamental entre el algoritmo de Retropropagación (*Backpropagation*) y el Descenso del Gradiente?

Backpropagation calcula las derivadas parciales de la pérdida respecto a cada parámetro mediante la regla de la cadena; el Descenso del Gradiente utiliza esos valores para actualizar los pesos.

Son dos fases complementarias del bucle de entrenamiento: la primera determina 'cuánto' contribuyó cada parámetro al error y la segunda ajusta los parámetros en consecuencia.

10. En el contexto de la optimización con descenso del gradiente, ¿cuál es la función principal del mecanismo de Momento (*Momentum*)?

Acumular un promedio móvil de gradientes pasados para acelerar el movimiento en direcciones consistentes y amortiguar las oscilaciones.

Simula la física de una bola rodando cuesta abajo, ganando velocidad en la dirección donde el gradiente apunta sostenidamente.

11. Si durante las primeras iteraciones del entrenamiento de un modelo la pérdida registrada muestra el valor `NaN`(Not a Number) o crece de forma desmedida, ¿cuáles de las siguientes intervenciones son adecuadas para diagnosticar o solucionar este problema?

* Verificar que se esté invocando la limpieza de gradientes (ej. `` `optimizer.zero_grad()` ``) en cada paso. 
* En marcos como PyTorch, los gradientes se acumulan por defecto; no limpiarlos causa que los pasos de actualización crezcan indefinidamente.

* Agregar una fase de calentamiento (*warmup*) o aplicar recorte de gradientes (*gradient clipping*). 
* Estas técnicas limitan la magnitud máxima de las actualizaciones impidiendo saltos destructivos en la superficie de pérdida.

* Reducir el valor de la tasa de aprendizaje inicial.
* Una tasa de aprendizaje alta es la causa más común de inestabilidad numérica y gradientes desbocados.

12. Un conjunto de datos consta de 50,000 ejemplos de entrenamiento. Si se utiliza un algoritmo de descenso del gradiente por mini-lotes con un tamaño de lote (*batch size*) de 100, ¿cuántas actualizaciones de parámetros (iteraciones) se habrán realizado al completar 1 época?

$500$ actualizaciones.
Una época requiere procesar los $50,000$ ejemplos; divididos en lotes de $100$, se ejecutan $\frac{50000}{100} = 500$ pasos de actualización.