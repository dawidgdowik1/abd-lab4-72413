-- Zapytanie 1: filtrowanie z użyciem funkcji na kolumnie data_zam
EXPLAIN ANALYZE
SELECT id, klient_id, kwota, data_zam
FROM zamowienia
