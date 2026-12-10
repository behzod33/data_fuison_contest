# Data Fusion Contest 2026 — техническое руководство

Краткое описание проекта — в [README.md](README.md).

Материалы участия в соревновании Data Fusion 2026 на [ODS.ai](https://ods.ai/competitions/data-fusion2026-heroes).
Каждая задача — в своей папке.

| Папка | Задача | Что внутри |
| --- | --- | --- |
| `01_guardian/` | «Guardian» | только данные соревнования, решения пока нет |
| `02_cyber_regiment/` | «Cyber Regiment» — табличная классификация: 199 основных и 2241 дополнительный признак, много пропусков и категориальных признаков | `notebooks/baseline_catboost.ipynb` — бейзлайн на CatBoost + Polars |
| `03_heroes/` | «Heroes of Gold and Move Points» — маршрутизация с временными окнами (VRPTW): построить маршруты героев так, чтобы собрать максимум золота за вычетом стоимости найма | `notebooks/baseline_greedy.ipynb` — жадный бейзлайн, `heroes_utils.py` — загрузка данных и подсчёт метрики |

Бейзлайны взяты из материалов соревнования; правила и описание задач — на страницах задач на ODS.ai.

## Как запустить

```bash
pip install polars pyarrow pandas numpy catboost scikit-learn matplotlib
```

Ноутбуки запускаются из своих папок `notebooks/`, данные лежат в `../data/`.
Задачу `03_heroes` можно запустить сразу: все её данные в git.

## Данные

Большие файлы `01_guardian` и `02_cyber_regiment` (до 0.9 ГБ каждый) не хранятся в git —
как их скачать: [DATASETS.md](DATASETS.md).
