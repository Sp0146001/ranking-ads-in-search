# Ранжирование объявлений в поиске

Учебное решение задачи ранжирования показов объявений. Модель выставляет
скор каждой паре `search_id, item_id` так, чтобы объявления с высокой
вероятностью открытия карточки и контакта с продавцом поднимались в топ-10
выдачи. Контакт (вес 3) ценнее открытия (вес 1).

**Метрика:** средний **NDCG@10** по выдачам, где хотя бы у одного объявления
`target > 0`. Вклад позиции `i` = `target / log₂(i + 1)`, позиции с единицы,
суммируются первые 10 объявлений; при равных скорах выше — лексикографически
меньший `item_id`.

## Структура

```
├── README.md              # этот файл
├── PLAN.md                # полный план работы (данные, метрика, фичи, модели, риски)
├── pack_submission.py     # упаковка прогноза для отправки (из задания)
├── requirements.txt
├── data/                  # train/test/sample_submission — локально, в git не входит
└── notebooks/
    ├── 01_eda.ipynb       # осмотр данных
    └── 02_solution.ipynb  # весь путь до submission (Restart & Run All)
```

## Установка

```bash
pip install -r requirements.txt
```

## Данные (не в репозитории)

Положить в `data/`:

- `data/train.csv.gz`
- `data/test.csv.gz`
- `data/sample_submission.csv`

## Порядок запуска

1. `notebooks/01_eda.ipynb` — осмотр данных и проверка метрики на бейзлайне.
2. `notebooks/02_solution.ipynb` — Kernel → Restart & Run All:
   признаки → кросс-валидация моделей → выбор лучшей → `submission.csv`.
3. Упаковка для отправки:

```bash
python pack_submission.py submission.csv --candidates data/test.csv.gz --output submission-top10.txt
```

## Подход

- Сравниваются варианты на одних и тех же фолдах (GroupKFold по `search_id`):
  бейзлайн `pctr`, pointwise «ожидаемый выигрыш» (`p_open + 2·p_contact`),
  `CatBoostRanker` под метрику, их бленд. Выбор — по числу на кросс-валидации.
- Детали: `PLAN.md` (в т.ч. §12 — план коммитов).

## Статус

В разработке.
