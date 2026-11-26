# Przykładowy dataset sprzedaży i zamówień

Fikcyjne dane do ćwiczeń z analizy danych. Dataset zawiera 10 zamówień.

## Klonowanie

```bash
git clone https://github.com/rozawir/sales-orders-sample-data.git
```

## Pliki

- `sprzedaz.csv` — dane sprzedażowe w formacie CSV, kodowanie UTF-8.

## Kolumny

- `data` — data zamówienia
- `nr_zamowienia` — unikalny numer zamówienia
- `produkt` — nazwa produktu
- `kategoria` — kategoria produktu
- `ilosc` — liczba sztuk
- `cena_jednostkowa` — cena jednej sztuki w PLN
- `miasto` — miasto dostawy
- `metoda_platnosci` — metoda płatności

Wartość pozycji można obliczyć jako `ilosc * cena_jednostkowa`. Wszystkie rekordy są fikcyjne.