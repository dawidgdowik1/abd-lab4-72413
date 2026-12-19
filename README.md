
| Zapytanie | Typ skanu (PRZED) | Execution Time (PRZED) | Typ skanu (PO) | Execution Time (PO) |
| :--- | :--- | :--- | :--- | :--- |
| Zapytanie 1 | Seq Scan on zamowienia | 9.390 ms | Bitmap Index Scan / Bitmap Heap Scan on zamowienia | 3.941 ms |
| Zapytanie 2 | Seq Scan on klienci + Seq Scan on zamowienia (SubPlan) | 5964.371 ms | Bitmap Index Scan on klienci + Hash Right Join (Seq Scan on zamowienia) | 27.289 ms |
