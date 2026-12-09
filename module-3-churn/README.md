# 📉 Module 3 — Customer Churn: Ансамблевые методы

**Автор:** Худышев Сергей Владимирович, группа АСОиУбз-23-2  
**Дисциплина:** Машинное обучение и искусственный интеллект  
**Дата:** 2026-12-09  

## 📊 Результаты экспериментов

| Модель | Accuracy | Precision | Recall | F1 | ROC-AUC | Время |
|--------|----------|-----------|--------|----|---------|-------|
| Random Forest | 0.7729 | 0.5584 | 0.6898 | 0.6172 | 0.8392 | 1.194 сек |
| XGBoost | 0.7991 | 0.6564 | 0.5107 | 0.5744 | 0.8411 | 3.561 сек |
| LightGBM | 0.7551 | 0.5271 | 0.7540 | 0.6205 | 0.8384 | 5.941 сек |
| CatBoost | 0.8027 | 0.6667 | 0.5134 | 0.5801 | 0.8450 | 3.532 сек |
| **LightGBM (Optuna)** | **0.7495** | **0.5181** | **0.8048** | **0.6304** | **0.8448** | — |
| Stacking (Bonus) | 0.8027 | 0.6491 | 0.5588 | 0.6006 | 0.8445 | — |

## 🚀 Быстрый старт

```python
import joblib
import requests
from io import BytesIO

BASE_URL = "https://github.com/THEDarkness5/ml_course_hudyshev/module-3-churn"
model = joblib.load(BytesIO(requests.get(f"{BASE_URL}/models/best_model.pkl").content))
```

## 📁 Структура папки модуля

- `notebook.ipynb` — полный отчёт из 14 разделов с кодом, графиками и выводами
- `data/` — датасет `telco_churn.csv` и описание признаков `churn_info.md`
- `models/` — сохранённые модели (`.pkl`), кодировщики, скейлер и метаданные (`.json`)
- `examples/` — сохранённые визуализации EDA, ROC-кривых, Feature Importance и SHAP
- `requirements.txt` — список зависимостей проекта
