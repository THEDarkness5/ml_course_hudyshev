# 🚢 Module 1 — Titanic: EDA + бинарная классификация

**Автор:** Худышев С. В., АСОиУбз-23-2 (ЗФО)  
**Дата обучения:** 2026-12-01

## 📊 Результаты (отложенная выборка, 20% train)

| Модель | Accuracy | Precision | Recall | F1 | ROC-AUC |
|--------|----------|-----------|--------|-----|---------|
| Logistic Regression | 0.804 | 0.783 | 0.681 | 0.729 | 0.849 |
| Decision Tree | 0.782 | 0.742 | 0.667 | 0.702 | 0.813 |
| Random Forest (бонус) | 0.804 | 0.827 | 0.623 | 0.711 | 0.847 |

**Время обучения:** 0.0024 сек (LR), 0.0018 сек (DT), 0.2455 сек (RF)

## 🚀 Быстрый старт

```python
import joblib
model = joblib.load('models/lr_model.pkl')
scaler = joblib.load('models/scaler.pkl')
```

Для загрузки по raw-ссылке после публикации в GitHub см. раздел 11 ноутбука (`REPO_BASE_URL`).

## 📁 Структура

- `notebook.ipynb` — полный отчёт (14 разделов)
- `models/` — модели (`lr_model.pkl`, `dt_model.pkl`, `rf_model.pkl`), `scaler.pkl`, `le_sex.pkl`, `feature_cols.json`, `metrics.json`
- `data/` — `train.csv`, `test.csv`, `titanic_info.md`
- `examples/` — графики (`eda_plots.png`, `roc_curves.png`, `confusion_matrices.png`)
- `requirements.txt` — зависимости
