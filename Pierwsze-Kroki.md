# Pierwsze kroki

## Co potrzebujesz

- hub SPIKE Prime i kabel USB,
- komputer z przeglądarką z obsługą Bluetooth i USB (Chrome lub Edge),
- naładowane baterie w hubach.

## 1. Zainstaluj Pybricks na hubie

1. Wejdź na https://code.pybricks.com i wybierz instalację firmware Pybricks dla SPIKE Prime. Strona sama pokazuje kolejne kroki, więc jeśli coś poniżej różni się od ekranu, wierz ekranowi.
2. Hub SPIKE Prime aktualizuje się przez USB w trybie bootloadera: **wyłącz hub, przytrzymaj przycisk Bluetooth i podłącz kabel USB**, trzymaj, aż dioda zacznie migać różowo-zielono-niebiesko, i dopiero wtedy puść.
3. Windows: czasem trzeba ręcznie doinstalować sterownik USB (strona to podpowie). Linux: potrzebne są reguły udev dla USB.
4. Jeśli dioda nie zapala się po ok. 5 sekundach: odłącz USB, wyjmij baterię, włóż ją z powrotem i spróbuj jeszcze raz.

## 2. Nazwij huby

Żeby się nie pomylić, nadajcie hubom różne nazwy (np. `main`, `chest`, `head`, `right_arm`, `left_arm`). Nazwę można zmienić w Pybricks Code po połączeniu z hubem (ustawienia huba).

## 3. Wgraj program

1. W Pybricks Code otwórz plik programu (np. `Huby/chest.py`).
2. Połącz się z hubem przez Bluetooth.
3. Uruchom program przyciskiem ▶. Program zostaje w hubie, więc można go potem uruchamiać przyciskiem na hubie.

Każdy hub ma **swój** plik:

| Hub | Plik |
|---|---|
| główny | `main.py` |
| klatka | `Huby/chest.py` |
| głowa | `Huby/head.py` |
| prawe ramię | `Huby/right_arm.py` |
| lewe ramię | `Huby/left_arm.py` |

## 4. Pierwszy test (bez silników)

1. Uruchom programy modułów (klatka, głowa, ramiona).
2. Uruchom `main.py` na hubie głównym.
3. W terminalu Pybricks Code powinno pojawiać się `Najniższe napięcie: ... mV`.
4. Światło huba głównego: zielone = wszystko dobrze. Żółte = bateria niska albo któryś moduł nie nadaje.
5. Naciśnij **prawy** przycisk na hubie głównym. W terminalu modułów powinno pojawić się `Odebrano gest: 1`.
6. Naciśnij **lewy** przycisk (STOP). Moduły wypiszą komunikat o STOP.

## Kolejność

Najpierw moduły, potem hub główny. Dopóki nie ma mapy portów i zabezpieczeń, **nie podłączajcie silników do testów komunikacji**. Zobacz [Bezpieczeństwo](Bezpieczenstwo).