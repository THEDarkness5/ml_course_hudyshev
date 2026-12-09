# 🏠 Module 2 — House Prices: предобработка и регрессия

**Автор:** Худышев С. В., АСОиУбз-23-2 (ЗФО)
**Дата обучения:** 2026-12-06
**Датасет:** [House Prices — Advanced Regression Techniques](https://www.kaggle.com/c/house-prices-advanced-regression-techniques)

## 📊 Результаты

Оценка на отложенной части train.csv (292 домов, 20 %); целевая — `log1p(SalePrice)`.

| Модель | RMSE (log) | MAE (log) | R² (log) | RMSE ($) |
|--------|-----------|-----------|----------|----------|
| Linear Regression | 0.1324 | 0.0912 | 0.8960 | $22 413 |
| Ridge | 0.1329 | 0.0881 | 0.8951 | $22 008 |
| Lasso | 0.1238 | 0.0823 | 0.9091 | $19 593 |
| ElasticNet | 0.1225 | 0.0817 | 0.9109 | $19 598 |

**Лучшая линейная модель (по CV):** ElasticNet
**Бонус (ансамбли):**

| Модель | RMSE (log) | MAE (log) | R² (log) | RMSE ($) |
|--------|-----------|-----------|----------|----------|
| Random Forest | 0.1390 | 0.0905 | 0.8854 | $21 562 |
| Gradient Boosting | 0.1196 | 0.0810 | 0.9151 | $18 576 |
| Stacking (Ridge+Lasso+GB) | 0.1206 | 0.0787 | 0.9137 | $19 182 |

**Время обучения:** < 0.04 сек на каждую линейную модель (подбор гиперпараметров — до 10 сек).

## 🚀 Быстрый старт

```python
import joblib, json, requests
from io import BytesIO

BASE_URL = "https://github.com/THEDarkness5/ml_course_hudyshev/module-2-house-prices"
model = joblib.load(BytesIO(requests.get(f"{BASE_URL}/models/lasso_model.pkl").content))
scaler = joblib.load(BytesIO(requests.get(f"{BASE_URL}/models/scaler.pkl").content))
feature_cols = requests.get(f"{BASE_URL}/models/feature_cols.json").json()
# дальше: predict_price(house_dict, model, scaler, feature_cols) — функция определена в notebook.ipynb (раздел 9)
```

## 📁 Структура

- `notebook.ipynb` — полный отчёт (14 разделов)
- `data/` — `train.csv`, `test.csv`, `house_prices_info.md`
- `models/` — модели `.pkl`, `scaler.pkl`, `feature_cols.json`, `metrics.json`, `model_metadata.json`
- `examples/` — графики (`eda_plots.png`, `residuals.png`, `predictions_scatter.png` и др.)
- `requirements.txt` — версии библиотек, в которых обучены модели

## ♻️ Воспроизведение

```bash
pip install -r requirements.txt
jupyter notebook notebook.ipynb   # запускать из папки module-2-house-prices/
```
