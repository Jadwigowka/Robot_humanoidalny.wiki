# Dodawanie komend i hubów

## Nowa komenda

Przykład: komenda **2 = emocja** (`argument_1` = numer emocji) dla głowy.

1. Wybierzcie wolny numer komendy (2-9) i wpiszcie go do tabeli w `documentation/Api.md` oraz na stronie [[Komunikacja](https://claude.ai/chat/Komunikacja)](Komunikacja). Wszyscy muszą mieć te same numery.
2. W pliku huba (np. `Huby/head.py`) dopiszcie obsługę w funkcji `obsluz_komende`:

```python
    if komenda == 0:
        zatrzymaj_silniki()
    elif komenda == 1:
        wykonaj_gest(argument_1)
    elif komenda == 2:
        wyswietl_emocje(argument_1)
    else:
        print("Nieznany numer komendy:", komenda)
```

3. W `main.py` komendę wysyła funkcja `wyslij_komende(cel, komenda, argument_1, argument_2)`. Na przykład emocja 1 do głowy (kanał 2):

```python
wyslij_komende(2, 2, 1)
```

Możecie ją wywołać z obsługi przycisków albo z innego miejsca.

## Nowy hub (miednica, nogi)

1. Skopiujcie `templates/limb_templates.py` do `Huby/` pod nową nazwą (np. `pelvis.py`).
2. Ustawcie `MOJ_KANAL` (miednica 5, prawa noga 7, lewa noga 8) i poprawcie nazwę w opisie na górze pliku.
3. W `main.py` dopiszcie kanał do listy `KANALY_MODULOW` (np. `[1, 2, 3, 4, 5]`), bo inaczej hub główny nie zobaczy baterii nowego huba.
4. Uzupełnijcie `documentation/Sprzet.md` (mapa portów) i `documentation/Api.md`.

## Zasady

- Numer kanału w pliku huba musi się zgadzać z tabelą kanałów.
- Nie dopisujcie sterowania silnikami, dopóki nie ma mapy portów w `documentation/Sprzet.md`.
- Każdą zmianę protokołu (liczby w komendzie, numery komend) ustalamy wspólnie i zmieniamy we wszystkich plikach naraz.