# Praktika 2: OLTP-model va OLAP-kub

Superstore Sales ma'lumotlarini onlayn manbadan olish, normallashtirilgan OLTP-modelni yaratish, yulduz sxemali OLAP-modelni qurish va OLAP operatsiyalarini bajarish (roll-up, drill-down, slice, dice, pivot).

## Fayllar

- `practice_02_oltp_olap.ipynb`: kod va natijalar.
- `Praktika_2_Otchet.docx`: hisobot.
- `quarterly_sales.png`: choraklar bo'yicha sotuv grafigi.

## Ishga tushirish

Notebook internetdan ma'lumotni yuklaydi, shuning uchun ulanish kerak.

```bash
pip install pandas matplotlib
jupyter notebook practice_02_oltp_olap.ipynb
```

Yoki Google Colab'da ochib **Runtime → Run all** tugmasini bosing.

Notebook ishga tushganda `sales_database.db` fayli yaratiladi. Bu fayl GitHub'ga yuklanmaydi (`.gitignore` ichida `*.db`).

## Asosiy natijalar

| Ko'rsatkich | Qiymat |
|---|---|
| Qatorlar | 8 399 |
| Jami sotuv | 14 915 600,82 |
| Jami foyda | 1 521 767,98 |
| Jami miqdor | 214 777 |
| OLTP jadvallari | Customers, Products, Orders, Order_Details |
| OLAP jadvallari | Fact_Sales, Dim_Date, Dim_Product, Dim_Customer |
