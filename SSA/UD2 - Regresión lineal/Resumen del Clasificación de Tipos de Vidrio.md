## 1. Contexto del Problema y Datos

El objetivo de este proyecto es clasificar fragmentos de vidrio basándose en su composición química. Esto tiene aplicaciones prácticas clave, como la investigación forense (por ejemplo, identificar el origen de un fragmento de vidrio en la escena de un crimen).

El conjunto de datos utilizado es el **Glass Identification Dataset** de la UCI. Contiene información sobre las siguientes características:

* **RI:** Índice de refracción.
* **Elementos Químicos (Na, Mg, Al, Si, K, Ca, Ba, Fe):** Medidos como el porcentaje en peso del óxido correspondiente.
* **glass-type:** Tipo de vidrio (variable objetivo que contiene categorías como ventanas de edificios, vehículos, vajilla, faros, etc.).

---
## 2. Preparación y Exploración de Datos

1. **Lectura de Datos:** Los datos se cargaron directamente desde el archivo `glass.data`, asignándoles nombres de columnas adecuados debido a que el archivo original no incluía cabecera.
2. **Visualización Inicial:** Se realizó un gráfico de dispersión centrado en el elemento Sodio (Na) frente al índice de cada muestra, permitiendo ver de manera visual cómo se distribuyen y solapan los diferentes tipos de vidrio.
3. **División de Datos (Split):** Se dividió el dataset en características independientes ($X$) y la variable objetivo ($y$), asignando un **70% para entrenamiento** (149 registros) y un **30% para validación** (65 registros) utilizando un estado aleatorio fijo (`random_state=42`) para garantizar la reproductibilidad.
---
## 3. Modelo y Entrenamiento

Se seleccionó un modelo de **Regresión Logística** (`LogisticRegression`).

Dado que el algoritmo requería más iteraciones para lograr encontrar los coeficientes óptimos (debido a la escala y cantidad de variables de la composición química), se incrementó el parámetro `max_iter` a `1000` iteraciones, asegurando la correcta convergencia del optimizador.

---
## 4. Evaluación de Resultados

Tras entrenar el modelo, se realizaron predicciones sobre ambos conjuntos para evaluar su rendimiento con la métrica de **Exactitud (Accuracy)**:

* **Exactitud en Entrenamiento:** `63.76%` (El modelo clasifica correctamente aprox. 64 de cada 100 muestras de entrenamiento).

* **Exactitud en Prueba (Test):** `67.69%` (El modelo clasifica correctamente aprox. 68 de cada 100 muestras nuevas).
### Interpretación de Resultados:

1. **Buen Ajuste y Generalización:** La exactitud en el conjunto de prueba es muy similar e incluso ligeramente superior a la del conjunto de entrenamiento. Esto indica que el modelo **no sufre de sobreentrenamiento** (*overfitting*). Un modelo con sobreentrenamiento tendría una precisión del 95% en entrenamiento pero bajaría drásticamente en test (por ejemplo, a un 50%).

2. **Rendimiento Sólido:** Clasificar correctamente casi el 68% de las muestras en un problema multiclase con 6 categorías activas y variables altamente correlacionadas es un resultado inicial bastante robusto.