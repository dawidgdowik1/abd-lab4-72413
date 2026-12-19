CREATE INDEX idx_zamowienia_data_zam_kwota ON zamowienia(data_zam, kwota);
CREATE INDEX idx_zamowienia_klient_id ON zamowienia(klient_id);
CREATE INDEX idx_klienci_miasto ON klienci(miasto);

ANALYZE klienci;
ANALYZE zamowienia;

EXPLAIN ANALYZE
SELECT id, klient_id, kwota, data_zam
FROM zamowienia
WHERE data_zam >= TIMESTAMP '2025-01-01 00:00:00'
  AND data_zam < TIMESTAMP '2026-01-01 00:00:00'
  AND kwota > 400;

EXPLAIN ANALYZE
SELECT k.email,
       COUNT(z.id) AS ile_zamowien
FROM klienci k
LEFT JOIN zamowienia z ON z.klient_id = k.id
WHERE k.miasto = 'Rzeszów'
GROUP BY k.id, k.email;
