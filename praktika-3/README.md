# Praktika 3: OLTP/OLAP, sводные таблицы, формула Байеса, дерево решений

Superstore Sales ma'lumotlari asosida:
- OLTP-model (4 jadval) va OLAP-kub (yulduz sxemasi) SQLite'da;
- OLAP operatsiyalari: roll-up, drill-down, slice, dice, pivot;
- Excel'da сводная таблица, группировка по кварталам, срез по году и диаграмма;
- формула Байеса (три станка);
- энтропия, прирост информации и дерево решений глубины 2.

## Fayllar

- `practice_3_oltp_and_olap.ipynb`: kod va natijalar (Google Colab / Jupyter).
- `Practice3_Excel.xlsx`: сводные таблицы, диаграмма, Байес, дерево решений.
- `Praktika_3_Otchet.docx`: hisobot.

## Ishga tushirish

Notebook internetdan ma'lumotni yuklaydi. Google Colab'da ochib **Runtime → Restart & Run all** ni bosing.

Excel faylida `Pivot!B3` katakchasidagi ro'yxatdan yilni tanlang (2009–2012).

## Asosiy natijalar

| Ko'rsatkich | Qiymat |
|---|---|
| Jami sotuv | 14 915 600,82 |
| Jami foyda | 1 521 767,98 |
| Bayes: eng yuqori brak ehtimoli | станки A va C (34,5 % har biri) |
| Ildiz entropiyasi | 0,971 |
| IG (Доход / Студент) | 0,256 / 0,125 |
| Дерево глубины 2: aniqlik | 80 % (8 dan 10), test qismida 50 % (1 dan 2) |
