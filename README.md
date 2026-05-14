# TFE — Predicción de Riesgo de Abandono de Tratamiento mediante Inteligencia Artificial

**Autor:** Rodrigo Galvez Pinto  
**Máster Universitario en Inteligencia Artificial — UNIR 2026**  
**Director:** Federico Muñoz Babiano

---

## Descripción del proyecto

Sistema predictivo basado en Machine Learning para identificar, con al menos 30 días de anticipación, a pacientes en riesgo de abandono de tratamiento en una clínica de gestión de enfermedades crónicas (Salud Integral Proactiva — SIP).

**Resultados empíricos obtenidos:**
- Random Forest: F1-Score = 0.7553 | AUC-ROC = 0.9373 | Recall = 0.784
- Reducción estimada del abandono: del 25% al 14.6% (−10.4 p.p.)
- Variable más predictiva: `engagement_score` (25.7% de importancia)

---

## Estructura del repositorio

```
notebooks_tfe/
├── 01_generacion_dataset.ipynb   # Generación del dataset sintético (5.000 pacientes, 21 variables)
├── 02_eda.ipynb                  # Análisis exploratorio completo con correlaciones y visualizaciones
├── 03_preprocesamiento.ipynb     # Pipeline de codificación, normalización y división de datos
├── 04_modelado.ipynb             # Entrenamiento LR / RF / XGBoost con Random Search y CV
├── 05_evaluacion.ipynb           # Métricas finales, análisis SHAP y equidad algorítmica
├── 06_sistema_scoring.ipynb      # Pipeline de scoring semanal y simulación A/B testing
├── data/
│   ├── dataset_sip.csv           # Dataset sintético generado (5.000 registros)
│   └── scoring_semanal.csv       # Scoring de riesgo para los 5.000 pacientes
└── models/
    ├── lr_model.pkl              # Regresión Logística optimizada
    ├── rf_model.pkl              # Random Forest optimizado (mejor F1-Score)
    ├── xgb_model.pkl             # XGBoost optimizado
    ├── preprocessor.pkl          # Pipeline de preprocesamiento ajustado
    └── resultados_finales.csv    # Tabla comparativa de métricas empíricas
```

---

## Requisitos

```bash
pip install -r requirements.txt
```

**Python 3.13+** recomendado.

---

## Cómo ejecutar

Ejecutar los notebooks en orden (01 → 06). Cada notebook genera los artefactos necesarios para el siguiente:

```bash
jupyter lab
```

O ejecutar desde terminal:

```bash
python3 01_generacion_dataset.py
python3 02_eda.py
python3 03_preprocesamiento.py
python3 04_modelado.py
python3 05_evaluacion.py
python3 06_sistema_scoring.py
```

---

## Metodología

El proyecto sigue el marco **CRISP-DM** (Cross-Industry Standard Process for Data Mining):

1. **Business Understanding** — Definición del problema de abandono en SIP
2. **Data Understanding** — EDA del dataset sintético de 5.000 pacientes
3. **Data Preparation** — Pipeline de preprocesamiento con scikit-learn
4. **Modeling** — Comparación de Regresión Logística, Random Forest y XGBoost
5. **Evaluation** — Métricas empíricas, análisis SHAP y equidad algorítmica
6. **Deployment** — Pipeline de scoring semanal operacional

---

## Resultados principales

| Modelo | F1-Score | AUC-ROC | Recall | Precision |
|---|---|---|---|---|
| Regresión Logística | 0.7335 | 0.9338 | 0.820 | 0.6634 |
| **Random Forest** | **0.7553** | **0.9373** | **0.784** | **0.7286** |
| XGBoost | 0.7540 | 0.9372 | 0.840 | 0.6840 |

**Top 3 predictores (Random Forest):**
1. `engagement_score` — 25.7%
2. `distancia_clinica_km` — 11.0%
3. `tasa_respuesta_mensajes` — 9.4%

---

## Declaración de uso de IA

En el desarrollo de este proyecto se han utilizado herramientas de IA (Claude, Anthropic) como apoyo en la estructuración del código, revisión y depuración. El diseño metodológico, las decisiones analíticas e interpretación de resultados son del autor.

---

## Licencia

Proyecto académico — UNIR 2026. No redistribuir sin autorización del autor.
