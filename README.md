# gpw-public-portfolio

Realny portfel akcji z GPW, prowadzony publicznie od pierwszego dnia.
Publikuję każdą transakcję po cenie, po której naprawdę ją zawarłem.
Niczego nie usuwam i nie poprawiam wstecz, także złych miesięcy.

## Zasady

- Spółki wybiera mój model uczenia maszynowego, zamrożony przed pierwszym zakupem.
  Nie publikuję modelu, danych uczących, strategii walidacji ani zmiennych objaśniających.
- Co miesiąc kupuję 24 spółki, każdą za taką samą kwotę (równe wagi).
- Każdy zakup to osobna transza, trzymana 3 miesiące. Jeśli model ponownie wybierze
  spółkę, którą już mam, dokupuję kolejną transzę.
- Benchmark: WIG.

## Wyniki

| Data | Zwrot portfela od startu | Zwrot WIG od startu | XIRR portfela | XIRR WIG |
|---|---:|---:|---:|---:|
| 2026-12-xx | 0,0% | 0,0% | – | – |

Opis informacji z tabeli:
- **Zwrot od startu:** ile urosła złotówka zainwestowana pierwszego dnia. Nowe wpłaty nie zmieniają wyniku, liczą się tylko zmiany cen, tak jak w indeksie giełdowym.
  Dlatego można go wprost porównać ze zmianą WIG od tego samego dnia.
- **XIRR:** średnioroczna stopa zwrotu z uwzględnieniem tego, kiedy i ile wpłaciłem. XIRR WIG to wynik, gdyby te same wpłaty, w te same dni, trafiły do WIG.

## Dane

Jeden plik na miesiąc: `picks/RRRR-MM.csv`, kolumny: `data,ticker,strona,cena`
(`strona`: `kup` albo `sprzedaj`; `cena` w zł, po której zawarłem transakcję).

Ponieważ wagi są równe, każdy może sam przeliczyć wyniki z tych plików.

### Idea stojąca za plikami `.ots` z katalogu `picks`

W skrócie, pliki `.ots` są dowodami daty. Każdy plik CSV z wybranymi przez model spółkami ma je obok siebie (np. `picks/2026-12.csv.ots`). Pochodzą z [OpenTimestamps](https://opentimestamps.org).

Daty commitów w Gicie można zmienić, więc same w sobie niczego nie dowodzą.
Plik `.ots` zawiera odcisk (hash) pliku CSV zapisany w blockchainie Bitcoina.
To dowód, że plik w tej dokładnie treści istniał najpóźniej w dniu zapisu w bloku.
Nikt, łącznie ze mną, nie może tego podrobić ani zmienić wstecz.

Weryfikacja: przeciągnij plik `.csv` i jego `.ots` na stronę [opentimestamps.org](https://opentimestamps.org).
Strona sprawdzi, czy odcisk pliku CSV zgadza się z zapisanym w `.ots`, i pokaże blok Bitcoina,
w którym ten odcisk zapisano, razem z jego datą. Jeśli plik zmieniono choćby o jeden znak,
weryfikacja się nie powiedzie.

## Plany

Wykresy wyników oraz test istotności statystycznej przewagi nad WIG. 

## Zastrzeżenie

To nie jest rekomendacja inwestycyjna.