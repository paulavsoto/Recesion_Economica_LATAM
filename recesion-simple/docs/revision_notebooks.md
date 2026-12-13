# Qué se corrigió de la primera versión (y por qué)

Resumen de la revisión de `Recesión_econòmica.ipynb` y `Revision_Limpieza_Tranformacion.ipynb`. Ordenado de más a menos importante.

## Lo que ya estaba bien
- Separar entrenamiento y prueba **por tiempo** (no al azar).
- Escalar solo con los datos de entrenamiento.
- Sospechar de un AUC = 1,0 (es señal de alerta).
- Usar logaritmo en variables muy asimétricas y comparar varios modelos.

## Problemas importantes

| # | Problema | Evidencia | Cómo quedó |
|---|---|---|---|
| 1 | **Las conclusiones no coincidían con los resultados.** Decían AUC = 1,000, pero la salida real era ≈ 0,55 (azar). | Salida de la celda de modelos | Las conclusiones se escriben mirando las tablas (notebook 03) |
| 2 | **Se excluyó el crecimiento del PIB de las variables del modelo.** Pero para que haya recesión mañana, el PIB de hoy tiene que ser negativo: es la variable más útil. | Lista `exclude` | Se incluye (año *t* y rezagos) |
| 3 | **El relleno de faltantes (MICE) se hizo con todos los datos**, incluido el periodo de prueba, y generó valores imposibles: inflación −960 %, reservas negativas, crédito de 277 % del PIB (el máximo real era 133 %). | Estadísticas descriptivas tras imputar | El relleno va dentro del `Pipeline`, solo con datos de entrenamiento |
| 4 | **Inversión extranjera directa mal etiquetada:** el código estaba en dólares, no en % del PIB. | Código `BX.KLT.DINV.CD.WD` | Se usa `BX.KLT.DINV.WD.GD.ZS` |
| 5 | **Afirmaciones sin cálculo que las respalde** (Venezuela, 2002 y 2020, inflación y deuda más altas en recesión). | No hay código que las produzca | Notebook 02 las calcula |
| 6 | **"Datos faltantes al azar" no se cumple:** 4 países del Caribe no tienen ningún dato de desempleo. | Notebook 01 (mapa de calor) | Se documenta y se rellena con la mediana |

## Problemas menores
- SMOTE y `class_weight` juntos corrigen dos veces el desbalance; además SMOTE crea casos inventados entre países distintos. → solo `class_weight`.
- La transformación `x − mínimo + 1` depende de la muestra; la variable de cuenta corriente se transformó sin necesitarlo, y el crédito (asimetría 1,8) no. → criterio |asimetría| > 1 para todas.
- Un solo corte con 22 casos positivos en la prueba es muy ruidoso. → se agrega validación cruzada temporal.
- Si un indicador fallaba en la descarga, el código seguía sin avisar. → ahora se detiene con error.
- "Mejor modelo" elegido a mano sin criterio. → se elige por PR-AUC y se compara con una regla simple.
- Se usaba Excel como archivo intermedio; ahora se usa CSV.

## Cosas que cambié respecto de la versión "avanzada"
- Quité México (tu Excel no lo tiene; si se agregaba, sus datos manuales quedaban vacíos).
- Usé la columna de desempleo de tu Excel en lugar de la del Banco Mundial.
- Simplifiqué: sin paquete `src/`, sin tests, sin CI. Todo el código está dentro de los notebooks.
