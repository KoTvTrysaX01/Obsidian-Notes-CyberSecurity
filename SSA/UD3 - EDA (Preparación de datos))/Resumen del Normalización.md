#### 1. Métricas Obtenidas

| Modelo                                     | Coeficiente de Determinación ($R^2$) | Error Cuadrático Medio (MSE) |
| :----------------------------------------- | :----------------------------------: | :--------------------------: |
| **Modelo 1: Sin Normalizar**               |             0.3602169102             |         0.1170582109         |
| **Modelo 2: Normalizado (StandardScaler)** |             0.3602297390             |         0.1170558636         |
| **Diferencia (Modelo 2 - Modelo 1)**       |            +0.0000128287             |        -0.0000023472         |
#### 2. Conclusiones Clave

* **Impacto en el Rendimiento:** La mejora en el coeficiente de determinación ($R^2$) y la reducción en el error cuadrático medio (MSE) son extremadamente pequeñas e insignificantes en términos prácticos (del orden de $10^{-5}$ y $10^{-6}$ respectivamente).

* **¿Por qué la normalización apenas cambió la precisión predictiva?:** La regresión lineal mediante mínimos cuadrados ordinarios (OLS) es matemáticamente equivalente con o sin transformaciones lineales de escala. Los coeficientes se ajustan proporcionalmente para compensar las diferencias de escala en las características de entrada, resultando en idénticas predicciones bajo aritmética perfecta.

* **Utilidad del Escalado:** Aunque no cambie la capacidad predictiva en este modelo simple, el escalado es crucial para:
  1. **Algoritmos basados en distancias** (como KNN o SVM).
 
  2. **Modelos con regularización** (Lasso, Ridge, ElasticNet) donde la penalización depende directamente de la magnitud de los coeficientes.

  3. **Optimización por descenso de gradiente**, ya que acelera la convergencia.