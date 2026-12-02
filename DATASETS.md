# Данные и модели — откуда скачать

Файлы ниже не хранятся в git (больше 50 МБ — лимит GitHub, либо закрытые данные). Скачайте их и положите по указанному пути.

| Путь | Размер | Откуда / как получить |
| --- | --- | --- |
| `01_guardian/data/train_part_{1,2,3}.parquet`, `pretrain_part_{1,2,3}.parquet`, `pretest.parquet` | 0.3–0.7 ГБ каждый | Data Fusion Contest 2026 на ODS.ai, задача «Guardian» |
| `02_cyber_regiment/data/train_main_features.parquet`, `train_extra_features.parquet`, `test_extra_features.parquet` | 0.1–0.9 ГБ | Data Fusion Contest 2026 на ODS.ai, задача «Cyber Regiment» |

Как скачать: зарегистрируйтесь на [ODS.ai](https://ods.ai/), примите правила соревнования и откройте вкладку «Данные» нужной задачи. Подтверждённая ссылка — на задачу «Heroes»: [ods.ai/competitions/data-fusion2026-heroes](https://ods.ai/competitions/data-fusion2026-heroes/dataset); остальные задачи того же соревнования открываются оттуда (точные адреса их страниц в проекте не сохранились).

Файлы меньше 50 МБ (`sample_submit.*`, `test.parquet`, `test_main_features.parquet`, `train_target.parquet`, данные `03_heroes/`) лежат в git.
