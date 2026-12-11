<html><head></head><body><h1>Komunikacja</h1>
<p>Pełny opis jest w <code>documentation/Api.md</code>. Tutaj skrót.</p>
<h2>Kanały</h2>

Kanał | Hub
-- | --
0 | główny (nadaje komendy)
1 | klatka piersiowa
2 | głowa
3 | prawe ramię
4 | lewe ramię
5 | miednica (zarezerwowany)
6 | wszystkie huby (tylko jako adres w komendzie)
7 | prawa noga (zarezerwowany)
8 | lewa noga (zarezerwowany)


<h2>Przyciski huba głównego</h2>
<ul>
<li>lewy: STOP do wszystkich, czyli <code>(numer, 6, 0, 0, 0)</code></li>
<li>prawy: gest 1 do wszystkich, czyli <code>(numer, 6, 1, 1, 0)</code></li>
</ul>
<h2>Wiadomość o baterii</h2>
<p>Moduł nadaje na swoim kanale <strong>jedną liczbę</strong>: napięcie baterii w miliwoltach (np. <code>7850</code> = 7,85 V). Patrz <a href="https://claude.ai/chat/Bateria">Bateria</a>.</p>
<h2>Ograniczenia</h2>
<ul>
<li>Wiadomość może mieć najwyżej 26 bajtów, więc wysyłamy tylko kilka liczb.</li>
<li>Gdy hub nic nie odebrał w ostatniej sekundzie, <code>observe</code> zwraca <code>None</code>.</li>
<li>Odbiór bywa mniej niezawodny, gdy hub jest jednocześnie połączony z komputerem.</li>
<li>Po włączeniu moduł <strong>nie wykonuje</strong> komendy, która została w powietrzu z poprzedniego razu (zapamiętuje jej numer).</li>
<li>Broadcast nie daje potwierdzenia, że komenda dotarła i została wykonana. Dlatego nie może być jedyną warstwą bezpieczeństwa.</li>
</ul></body></html># Komunikacja

Pełny opis jest w `documentation/Api.md`. Tutaj skrót.

## Kanały

| Kanał | Hub |
|---:|---|
| 0 | główny (nadaje komendy) |
| 1 | klatka piersiowa |
| 2 | głowa |
| 3 | prawe ramię |
| 4 | lewe ramię |
| 5 | miednica (zarezerwowany) |
| 6 | wszystkie huby (tylko jako adres w komendzie) |
| 7 | prawa noga (zarezerwowany) |
| 8 | lewa noga (zarezerwowany) |

Hub główny nadaje na kanale 0 i słucha kanałów modułów. Każdy moduł słucha tylko kanału 0 i nadaje na swoim kanale.

## Komenda (kanał 0)

Komenda to 5 liczb:

```
(numer_komendy, cel, komenda, argument_1, argument_2)
```

| Liczba | Znaczenie |
|---|---|
| `numer_komendy` | 1-255, zmienia się przy każdej nowej komendzie, potem znowu od 1. Po nim moduł wie, że komenda jest nowa |
| `cel` | 1, 2, 3, 4 = jeden hub (jego kanał), **6 = wszystkie huby** |
| `komenda` | co zrobić |
| `argument_1`, `argument_2` | dodatkowe liczby (np. numer gestu), gdy niepotrzebne: 0 |

| `komenda` | Nazwa | Stan |
|---|---|---|
| 0 | STOP | odbierany, w klatce zatrzymuje silniki |
| 1 | gest (`argument_1` = numer gestu) | odbierany, na razie tylko komunikat |
| 2-9 | wolne | do ustalenia |

## Przyciski huba głównego

- lewy: STOP do wszystkich, czyli `(numer, 6, 0, 0, 0)`
- prawy: gest 1 do wszystkich, czyli `(numer, 6, 1, 1, 0)`

## Wiadomość o baterii

Moduł nadaje na swoim kanale **jedną liczbę**: napięcie baterii w miliwoltach (np. `7850` = 7,85 V). Patrz [[Bateria](https://claude.ai/chat/Bateria)](Bateria).

## Ograniczenia

- Wiadomość może mieć najwyżej 26 bajtów, więc wysyłamy tylko kilka liczb.
- Gdy hub nic nie odebrał w ostatniej sekundzie, `observe` zwraca `None`.
- Odbiór bywa mniej niezawodny, gdy hub jest jednocześnie połączony z komputerem.
- Po włączeniu moduł **nie wykonuje** komendy, która została w powietrzu z poprzedniego razu (zapamiętuje jej numer).
- Broadcast nie daje potwierdzenia, że komenda dotarła i została wykonana. Dlatego nie może być jedyną warstwą bezpieczeństwa.