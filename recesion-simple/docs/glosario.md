# Glosario (para explicar tu proyecto)

**Panel de datos:** tabla con una fila por país y año.

**Variable objetivo (target):** lo que queremos predecir. Aquí: ¿habrá recesión sostenida el próximo año? (1 = sí, 0 = no).

**Features:** las variables que el modelo usa para predecir (PIB, inflación, deuda…).

**Recesión sostenida:** PIB negativo en dos años consecutivos.

**Clases desbalanceadas:** hay muchos más 0 que 1 (~93 % vs ~7 %). Un modelo que siempre dice "no hay recesión" acertaría ~93 %, pero sería inútil.

**Fuga de información (data leakage):** cuando el modelo "ve" algo que en la vida real no conocería (datos del futuro o de la prueba). Da resultados falsamente buenos.

**Entrenamiento / prueba:** el modelo aprende con los datos de entrenamiento y se evalúa con datos de prueba que nunca vio. En series de tiempo se separan por fecha.

**Pipeline:** cadena de pasos (rellenar → escalar → modelo) que se ajusta solo con los datos de entrenamiento y se aplica igual a los de prueba.

**Imputación:** rellenar datos faltantes. Aquí con la mediana de entrenamiento.

**Escalar (StandardScaler):** poner todas las variables en una escala comparable (media 0, desviación 1).

**Transformación logarítmica:** comprime valores muy grandes para que no dominen.

**Baseline (regla simple):** una referencia fácil que el modelo debe superar para justificarse.

**Regresión logística:** modelo simple que da una probabilidad; sus coeficientes se pueden interpretar.

**Random Forest / Gradient Boosting:** modelos basados en muchos árboles de decisión; más flexibles, menos interpretables.

**ROC-AUC:** 0,5 = azar, 1 = perfecto. Mide si el modelo asigna más probabilidad a los casos reales de recesión.

**PR-AUC:** similar, pero más exigente con clases desbalanceadas. El "azar" es el % de casos positivos.

**Recall:** de las recesiones reales, ¿cuántas detectamos?

**Precisión:** de las alertas emitidas, ¿cuántas eran recesiones reales?

**Matriz de confusión:** tabla de aciertos y errores (verdaderos/falsos positivos y negativos).

**Validación cruzada temporal:** repetir la evaluación en varios bloques de tiempo (siempre entrenando con el pasado) para ver si el resultado es estable.
