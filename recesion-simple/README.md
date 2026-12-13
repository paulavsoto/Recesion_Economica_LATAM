# Recesiones en América Latina y el Caribe (1990-2023)

Proyecto de análisis de datos y **machine learning** para estudiar y predecir **recesiones sostenidas** (PIB negativo dos años seguidos) en 32 países de la región, usando datos del Banco Mundial, del FMI y la OIT.

**Autora:** Paula Venegas · Socióloga (ARCIS) · Data Science (UDD)

## Preguntas

1. ¿Qué países y qué años concentran más recesiones sostenidas (PIB negativo dos años seguidos) en América Latina y el Caribe?
2. ¿En qué se diferencia un país en recesión de uno que está creciendo en términos macroeconómicos?
3. Con los datos de un año, ¿podemos predecir si el país estará en recesión el año siguiente? ¿El Machine Learning supera a una regla simple?

## Resultados

> ⚠️ **Completar después de ejecutar los notebooks.**

| Modelo | ROC-AUC | PR-AUC | Recall | Precisión |
|---|---|---|---|---|
| Regla 1: nunca hay recesión | 0,50 | _…_ | 0 | – |
| Regla 2: PIB<0 ⇒ alerta | _…_ | _…_ | _…_ | _…_ |
| Regresión logística | _…_ | _…_ | _…_ | _…_ |
| Random Forest | _…_ | _…_ | _…_ | _…_ |
| Gradient Boosting | _…_ | _…_ | _…_ | _…_ |

**Conclusión principal:** _(escríbela con tus palabras después de ver los resultados)_

## Estructura

```
├── README.md
├── requirements.txt
├── data/
│   ├── raw/              datos originales (datos_faltantes.xlsx; wb_indicadores.csv se crea al descargar)
│   └── processed/        datos ya unidos y revisados
├── notebooks/
│   ├── 01_datos.ipynb         descarga, unión y revisión de datos faltantes
│   ├── 02_exploracion.ipynb   análisis exploratorio
│   └── 03_modelo.ipynb        machine learning
├── reports/figures/      gráficos generados
└── docs/
    ├── revision_notebooks.md  qué se corrigió de la primera versión y por qué
    └── glosario.md            términos explicados simple
```

## Cómo ejecutarlo

```bash
pip install -r requirements.txt
jupyter notebook          # abrir y ejecutar en orden: 01 → 02 → 03
```

El notebook 01 necesita internet (descarga del Banco Mundial) y guarda el resultado, así que solo se descarga una vez.

## Decisiones importantes del modelo

| Decisión | Por qué |
|---|---|
| Predecir la recesión del año *t+1* usando solo datos hasta *t* | No usar información del futuro |
| Incluir el crecimiento del PIB de *t* y rezagos | Es condición necesaria para que haya recesión en *t+1* |
| Separar por tiempo (entrenar ≤ 2014, probar ≥ 2016) | Así se simula predecir el futuro de verdad |
| Rellenar faltantes **dentro** del `Pipeline` | Evita que los datos de prueba influyan en el entrenamiento |
| `class_weight="balanced"` en vez de SMOTE | Solo ~7 % son recesiones; SMOTE crearía casos inventados |
| Comparar contra una regla simple | Un modelo solo vale si la supera |
| PR-AUC además de ROC-AUC | Es más exigente con clases desbalanceadas |

## Limitaciones

- Pocos eventos (~70 recesiones en total, ~20 en el conjunto de prueba): los resultados son inestables.
- Las crisis golpean a varios países a la vez (2009, 2020), así que las filas no son independientes.
- Cuatro países del Caribe no tienen datos de desempleo; se rellenan con la mediana.
- Es una asociación estadística, no una explicación causal.

## Próximos pasos

- [ ] Rellenar faltantes con `IterativeImputer` y comparar
- [ ] Agregar variables (tipo de cambio real, términos de intercambio)
- [ ] Probar XGBoost y explicar con SHAP
- [ ] Dashboard sencillo con Streamlit

## Fuentes

Banco Mundial (World Development Indicators) 
FMI (deuda pública, inflación y desempleo en `datos_faltantes.xlsx`; *anota aquí la fuente exacta y la fecha de descarga*).
