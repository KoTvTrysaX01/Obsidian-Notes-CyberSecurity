## 1. Definición del Problema e Información disponible

El objetivo de esta práctica es construir un clasificador binario utilizando **Regresión Logística**. Para entrenar el modelo, se cuenta con un dataset de 10 ejemplos con 3 variables predictoras y una variable objetivo:

*   **`https`**: 1 si el sitio web usa HTTPS, 0 si no lo usa.

*   **`longitud_url`**: Número de caracteres de la URL.

*   **`tiene_ip`**: 1 si la URL contiene una dirección IP numérica directa, 0 si tiene un dominio estándar.

*   **`phishing`** *(Variable Objetivo)*: 1 si es una página de phishing, 0 si es una página legítima.

---
## 2. Flujo de Desarrollo del Modelo

1.  **División de Datos**: Se dividieron de forma representativa los datos en un conjunto de **Entrenamiento (70%)** para ajustar los pesos del modelo, y un conjunto de **Prueba (30%)** para evaluar de forma objetiva su rendimiento.

2.  **Entrenamiento**: Se utilizó la clase `LogisticRegression` de la librería `scikit-learn` para ajustar el modelo con las características `https`, `longitud_url` y `tiene_ip` del conjunto de entrenamiento.

3.  **Predicción y Validación**: El modelo obtuvo un **Accuracy (Precisión) del 100%** sobre los datos de prueba, prediciendo correctamente todos los casos del conjunto de test.

---
## 3. Análisis de Casos Nuevos y Probabilidades
  
Para profundizar en el comportamiento del modelo, se evaluaron dos escenarios hipotéticos analizando la probabilidad estimada de pertenecer a la clase de Phishing ($P(y = 1)$):

*   **Caso 1 `[[1, 70, 1]]`** (Tiene HTTPS, longitud de 70 y contiene IP):

    *   **Probabilidad de Phishing**: **95.02%**

    *   **Explicación**: A pesar de contar con protocolo seguro HTTPS, la alta longitud de la URL y, sobre todo, el uso de una dirección IP (comportamiento típico de servidores sospechosos o maliciosos) influyen fuertemente para que el modelo lo clasifique como phishing.

*   **Caso 2 `[[1, 20, 0]]`** (Tiene HTTPS, longitud de 20 y no contiene IP):

    *   **Probabilidad de Phishing**: **0.01%**

    *   **Explicación**: Cumple con todos los estándares de seguridad y confianza (usa HTTPS, URL muy corta y no oculta su dominio detrás de una IP), lo que hace que el modelo determine con casi absoluta certeza que es un sitio legítimo.

---
## 4. Limitaciones y Consideraciones en Entornos Reales

Aunque un modelo pueda reportar una precisión teórica del 100%, **no es seguro utilizarlo de forma directa** y exclusiva para proteger a una empresa real por las siguientes razones:

*   **Simplicidad de las Variables (Underfitting de características)**: Tres variables son insuficientes en un escenario real. Los atacantes modernos pueden comprar certificados SSL legítimos (HTTPS), acortar sus URL y utilizar dominios registrados para eludir estas reglas tan sencillas.

*   **Riesgo de Sobreaprendizaje (Overfitting)**: Si el modelo se entrena con un conjunto de datos reducido y sesgado, aprenderá de memoria los patrones y fallará catastróficamente ante nuevas estrategias de ingeniería social y malware.

*   **Evasión Continua**: El cibercrimen muta de forma constante, por lo que los sistemas de defensa requieren de un aprendizaje continuo, análisis de reputación de dominios, heurística avanzada y más capas de seguridad.