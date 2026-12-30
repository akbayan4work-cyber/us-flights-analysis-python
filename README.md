# Авиарейсы США: анализ 7 млн записей

Когда летают, почему отменяют рейсы и на каких маршрутах опаздывают: 7 009 728 рейсов за 2008 год.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square) ![seaborn](https://img.shields.io/badge/seaborn-4C72B0?style=flat-square) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

[Открыть ноутбук](flights_analysis.ipynb)

![Число рейсов по дням](images/01-daily-flights.png)

## Главные выводы

| Что видно в данных | Цифры |
|---|---|
| Отменённых рейсов | 137 434, или 2,0% |
| Самая частая причина отмен | погода 54 904, на втором месте перевозчик 54 330 |
| Меньше всего отмен из-за погоды | в октябре |
| Больше всего отмен у перевозчика MQ | 18 331 |
| Самый загруженный час вылета | 8:00, 6,4% рейсов |
| Утром вылетают раньше расписания | в среднем на 4,3 мин в 5 часов и на 1,6 мин в 6 часов |
| Самый частый маршрут | Сан-Франциско – Лос-Анджелес |
| В выходные рейсов меньше | суббота 857 536, среда 1 039 665 |

В апреле больше всего отмен по вине перевозчика. Чаще всех их отменял перевозчик AA: 3 696 рейсов, у следующего перевозчика 533.

![Причины отмен по месяцам](images/02-cancellation-reasons.png)

## Как сделан анализ

1. **Загрузка.** Сжатый файл читается без распаковки, только 19 нужных столбцов. Компактные типы `uint8`, `uint16` и `float32` экономят память.
2. **Календарь.** Рейсы посчитаны по дням, недельные колебания сглажены скользящим средним за 7 дней.
3. **Час вылета.** Время `hhmm` переведено в час, по нему посчитаны рейсы, отмены и средняя задержка.
4. **Отмены.** Коды причин расшифрованы и показаны по месяцам и перевозчикам.
5. **Маршруты.** Найдены пять направлений с наибольшим числом задержек вылета, на них 668 рейсов с погодной задержкой.

```python
completed = flights_df[flights_df['Cancelled'] == 0]
avg_delay = completed.groupby("DepHour")["DepDelay"].mean()
early_departure_hours = avg_delay[avg_delay < 0]
```

## Как запустить

```bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook flights_analysis.ipynb
```

Файл `flights_2008.csv.bz2` (около 110 МБ) в репозиторий не входит. Описание полей есть на сайте [Bureau of Transportation Statistics](https://www.transtats.bts.gov/Fields.asp?gnoyr_VQ=FGJ). Результаты и графики сохранены в ноутбуке.

---

Загрузка данных, обзор и график рейсов по дням (разделы 1 и 2) даны в учебном задании, ответы на вопросы и код в разделах 3–8 выполнены мной. Оформление ноутбука и README подготовлены с помощью Claude.

**Автор:** Акбаян Молдашова, аналитик данных · [другие проекты](https://github.com/akbayan4work-cyber?tab=repositories)
