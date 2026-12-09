# Описание датасета Telco Customer Churn

## Общая характеристика
- **Источник:** Kaggle / IBM Sample Data Sets (`WA_Fn-UseC_-Telco-Customer-Churn.csv`)
- **Ссылка:** https://www.kaggle.com/datasets/blastchar/telco-customer-churn
- **Объём выборки:** 7043 клиента, 21 столбец (19 исходных признаков + `customerID` + целевая переменная `Churn`)
- **Тип задачи:** Бинарная классификация (прогнозирование оттока клиентов)

## Распределение целевой переменной (`Churn`)
- `No` (клиент остался): **5174** (73.46%)
- `Yes` (клиент ушёл): **1869** (26.54%)

## Описание признаков
1. `customerID` (object) — уникальный идентификатор клиента (удаляется при обучении).
2. `gender` (object) — пол клиента (`Male`, `Female`).
3. `SeniorCitizen` (int64) — является ли клиент пенсионером (`0` — нет, `1` — да).
4. `Partner` (object) — наличие супруга/партнёра (`Yes`, `No`).
5. `Dependents` (object) — наличие иждивенцев (`Yes`, `No`).
6. `tenure` (int64) — длительность сотрудничества с компанией в месяцах (от 0 до 72).
7. `PhoneService` (object) — подключение телефонной связи (`Yes`, `No`).
8. `MultipleLines` (object) — несколько телефонных линий (`Yes`, `No`, `No phone service`).
9. `InternetService` (object) — тип интернет-провайдера (`DSL`, `Fiber optic`, `No`).
10. `OnlineSecurity` (object) — услуга онлайн-безопасности (`Yes`, `No`, `No internet service`).
11. `OnlineBackup` (object) — облачное резервное копирование (`Yes`, `No`, `No internet service`).
12. `DeviceProtection` (object) — защита устройств (`Yes`, `No`, `No internet service`).
13. `TechSupport` (object) — приоритетная техническая поддержка (`Yes`, `No`, `No internet service`).
14. `StreamingTV` (object) — потоковое ТВ (`Yes`, `No`, `No internet service`).
15. `StreamingMovies` (object) — потоковое кино (`Yes`, `No`, `No internet service`).
16. `Contract` (object) — тип договора (`Month-to-month`, `One year`, `Two year`).
17. `PaperlessBilling` (object) — электронный документооборот (`Yes`, `No`).
18. `PaymentMethod` (object) — способ оплаты (`Electronic check`, `Mailed check`, `Bank transfer (automatic)`, `Credit card (automatic)`).
19. `MonthlyCharges` (float64) — размер ежемесячного платежа ($).
20. `TotalCharges` (object → float64) — общая сумма платежей за всё время; содержит 11 пустых пробелов (`' '`) для новых клиентов с `tenure = 0`, заполняется медианой (`1397.475`).
21. `Churn` (object → int) — целевой признак оттока (`No` → `0`, `Yes` → `1`).

## Созданные признаки (Feature Engineering)
- `TenureYears` = `tenure / 12` — стаж клиента в годах.
- `AvgMonthlyCharge` = `TotalCharges / (tenure + 1)` — средний фактический чек за месяц.
- `IsNewClient` = `(tenure <= 6).astype(int)` — индикатор нового клиента (первые полгода).
- `HasMultipleServices` — общее число подключённых дополнительных услуг.
