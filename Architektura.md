# Architektura

Robot jest podzielony na niezależne moduły. Każdy moduł ma własny hub SPIKE Prime i własny program. Huby rozmawiają przez Bluetooth (Pybricks `BLERadio`): każdy hub **nadaje** na swoim kanale, a inne huby mogą go **słuchać**. Nie ma parowania.

```
                 komendy (kanał 0)
        +--------------------------------+
        |                                v
 +-------------+    bateria      +----------------+
 | Hub główny  | <-------------- | Klatka   (1)   |
 |  main.py    | <-------------- | Głowa    (2)   |
 |  kanał 0    | <-------------- | Prawe ramię (3)|
 +-------------+ <-------------- | Lewe ramię  (4)|
                                 +----------------+
```

## Co robi hub główny (`main.py`)

- czyta lewy i prawy przycisk i wysyła komendy,
- odczytuje własną baterię i baterie modułów,
- pokazuje **najniższe** napięcie kolorem światła i dźwiękiem,
- zgłasza brak danych z modułu (światło żółte).

## Co robi każdy moduł (`Huby/*.py`)

- nadaje napięcie swojej baterii i pokazuje je własnym światłem,
- odbiera komendy z kanału 0,
- sprawdza format i numer komendy (stare i cudze komendy ignoruje),
- kieruje STOP albo gest do właściwej funkcji.

## Przepływ danych

1. Moduł wysyła napięcie baterii na swoim kanale.
2. Hub główny obserwuje kanały modułów.
3. Ktoś naciska przycisk na hubie głównym.
4. Hub główny wysyła komendę na kanale 0.
5. Moduły sprawdzają, czy komenda jest do nich, i ją wykonują.

## Szablon

`templates/limb_templates.py` to wzór programu modułu. Przy nowym hubie kopiujemy go i zmieniamy kanał (patrz [[Dodawanie komend i hubów](https://claude.ai/chat/Dodawanie-komend-i-hubow)](Dodawanie-komend-i-hubow)).

## Czego jeszcze brakuje

- mapy portów silników i prawdziwego sterowania silnikami (w klatce są pierwsze silniki),
- gestów i wzorów emocji na matrycach głowy,
- potwierdzeń odbioru komend,
- watchdogu (wykrycie utraty łączności),
- obsługi miednicy i nóg,
- połączenia modułu AI z hubem głównym,
- testów na prawdziwym robocie.