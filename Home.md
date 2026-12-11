<html><head></head><body><h1>Robot humanoidalny LEGO SPIKE Prime</h1>
<p>Witamy w wiki projektu. Budujemy robota humanoidalnego z LEGO SPIKE Prime. Każda część robota ma własny hub z własnym programem, a hub główny wysyła komendy i pilnuje baterii.</p>
<h2>Plan projektu</h2>

Etap | Co robi robot | Stan
-- | -- | --
1 | gada, twarz na matrycach, obrót tułowia, ruch rękami | w trakcie (komunikacja i bateria działają jako szkielet)
2 | ściskanie przedmiotów, nogi | później
3 | chodzenie | później


<h2>Spis stron</h2>
<ul>
<li><a href="https://claude.ai/chat/Architektura">Architektura</a>: jak jest zbudowane oprogramowanie</li>
<li><a href="https://claude.ai/chat/Pierwsze-kroki">Pierwsze kroki</a>: instalacja Pybricks, wgrywanie programów, pierwszy test</li>
<li><a href="https://claude.ai/chat/Komunikacja">Komunikacja</a>: kanały, komendy, wiadomości o baterii</li>
<li><a href="https://claude.ai/chat/Dodawanie-komend-i-hubow">Dodawanie komend i hubów</a>: jak coś dopisać</li>
<li><a href="https://claude.ai/chat/Bateria">Bateria</a>: sygnalizacja i pomiar progów</li>
<li><a href="https://claude.ai/chat/AI-i-glos">AI i głos</a>: Gemini i synteza mowy</li>
<li><a href="https://claude.ai/chat/Bezpieczenstwo">Bezpieczeństwo</a>: zasady przed pierwszym ruchem</li>
<li><a href="https://claude.ai/chat/Testowanie-i-problemy">Testowanie i problemy</a>: lista kontrolna i typowe błędy</li>
</ul>
<h2>Ważne</h2>
<p>Całość jest na razie <strong>szkieletem</strong>. Kod był sprawdzany składniowo i na atrapach, ale ruch silników, matryce, Bluetooth i baterię trzeba przetestować na prawdziwych hubach. Przed uruchomieniem jakiegokolwiek ruchu przeczytajcie stronę <a href="https://claude.ai/chat/Bezpieczenstwo">Bezpieczeństwo</a>.</p>
<p>Szczegółowe dokumenty techniczne są też w folderze <code>documentation/</code> w repozytorium.</p></body></html># Robot humanoidalny LEGO SPIKE Prime

Witamy w wiki projektu. Budujemy robota humanoidalnego z LEGO SPIKE Prime. Każda część robota ma własny hub z własnym programem, a hub główny wysyła komendy i pilnuje baterii.

## Plan projektu

| Etap | Co robi robot | Stan |
|---|---|---|
| 1 | gada, twarz na matrycach, obrót tułowia, ruch rękami | w trakcie (komunikacja i bateria działają jako szkielet) |
| 2 | ściskanie przedmiotów, nogi | później |
| 3 | chodzenie | później |

## Moduły i kanały

| Moduł | Kanał | Plik |
|---|---:|---|
| Hub główny | 0 | `main.py` |
| Klatka piersiowa | 1 | `Huby/chest.py` |
| Głowa | 2 | `Huby/head.py` |
| Prawe ramię | 3 | `Huby/right_arm.py` |
| Lewe ramię | 4 | `Huby/left_arm.py` |
| Miednica | 5 | do przygotowania |
| Wszystkie huby (adres w komendzie) | 6 | |
| Prawa noga | 7 | do przygotowania |
| Lewa noga | 8 | do przygotowania |

## Spis stron

- [[Architektura](https://claude.ai/chat/Architektura)](Architektura): jak jest zbudowane oprogramowanie
- [[Pierwsze kroki](https://claude.ai/chat/Pierwsze-kroki)](Pierwsze-kroki): instalacja Pybricks, wgrywanie programów, pierwszy test
- [[Komunikacja](https://claude.ai/chat/Komunikacja)](Komunikacja): kanały, komendy, wiadomości o baterii
- [[Dodawanie komend i hubów](https://claude.ai/chat/Dodawanie-komend-i-hubow)](Dodawanie-komend-i-hubow): jak coś dopisać
- [[Bateria](https://claude.ai/chat/Bateria)](Bateria): sygnalizacja i pomiar progów
- [[AI i głos](https://claude.ai/chat/AI-i-glos)](AI-i-glos): Gemini i synteza mowy
- [[Bezpieczeństwo](https://claude.ai/chat/Bezpieczenstwo)](Bezpieczenstwo): zasady przed pierwszym ruchem
- [[Testowanie i problemy](https://claude.ai/chat/Testowanie-i-problemy)](Testowanie-i-problemy): lista kontrolna i typowe błędy

## Ważne

Całość jest na razie **szkieletem**. Kod był sprawdzany składniowo i na atrapach, ale ruch silników, matryce, Bluetooth i baterię trzeba przetestować na prawdziwych hubach. Przed uruchomieniem jakiegokolwiek ruchu przeczytajcie stronę [[Bezpieczeństwo](https://claude.ai/chat/Bezpieczenstwo)](Bezpieczenstwo).

Szczegółowe dokumenty techniczne są też w folderze `documentation/` w repozytorium.