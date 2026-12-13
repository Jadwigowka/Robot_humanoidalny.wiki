<html><head></head><body><h1>Robot humanoidalny LEGO SPIKE Prime</h1>
<p>Budujemy robota humanoidalnego z LEGO SPIKE Prime. Każda część robota ma własny hub z własnym programem (Pybricks), a hub główny wysyła komendy i pilnuje baterii. Komputer ma docelowo dołożyć rozmowę z AI i głos.</p>
<p><em>Stan na 13 grudnia 2026 (commit <code>674dd27</code>).</em></p>
<h2>W liczbach</h2>

  |  
-- | --
Huby w kodzie | 5 (główny, klatka, głowa, prawe ramię, lewe ramię) + 2 planowane (nogi)
Pliki Python | 8 (main.py, 4 programy w Huby/, szablon, 2 pliki w ai/)
Linijki Python | 923 (w tym 618 linijek kodu, bez pustych i samych komentarzy)
Dokumentacja | 328 linijek w plikach .md w repo + ta wiki
Silniki przypisane do portów w kodzie | 12 (README deklaruje 15)
Emocje na twarzy 6x6 | 15 wzorów (4 matryce 3x3)
Komendy | 2 zaimplementowane: STOP i gest (kody 2-9 wolne)


<h2>Szybki start</h2>
<ol>
<li>Zainstaluj Pybricks na każdym hubie.</li>
<li>Wgraj do każdego huba jego plik (patrz tabela wyżej).</li>
<li>Uruchom moduły, potem hub główny.</li>
<li>W terminalu głównego huba sprawdź <code>Najniższe napięcie: ... mV</code>.</li>
<li>Przetestuj przyciski <strong>bez podłączonych silników</strong>.</li>
</ol>
<p>Szczegóły: <a href="https://claude.ai/chat/Pierwsze-kroki">Pierwsze kroki</a>.</p>
<h2>Najważniejsze zasady</h2>
<ul>
<li>Zanim ruszą silniki, przeczytajcie <a href="https://claude.ai/chat/Bezpieczenstwo">Bezpieczeństwo</a>. STOP <strong>nie zastępuje</strong> odcięcia zasilania.</li>
<li>Pierwsze testy ruchu na stojaku, z małym zakresem i prędkością.</li>
<li>Klucza API do AI nie wpisujemy do kodu ani do repo.</li>
</ul>
<h2>Następne kroki</h2>
<ol>
<li>Sprawdzić na robocie porty, kierunki obrotu i zakresy ruchu silników.</li>
<li>Przetestować STOP na prawdziwych hubach i dodać niezależne odcięcie zasilania.</li>
<li>Zmierzyć prawdziwe progi baterii.</li>
<li>Podpiąć emocje pod komendę i zaprogramować pierwsze gesty.</li>
<li>Dodać watchdog (wykrycie utraty łączności).</li>
<li>Połączyć moduł AI z hubem głównym.</li>
</ol>
<h2>Spis stron</h2>
<ul>
<li><a href="https://claude.ai/chat/Architektura">Architektura</a>: jak jest zbudowane oprogramowanie</li>
<li><a href="https://claude.ai/chat/Pierwsze-kroki">Pierwsze kroki</a>: instalacja Pybricks, wgrywanie programów, pierwszy test</li>
<li><a href="https://claude.ai/chat/Komunikacja">Komunikacja</a>: kanały, komendy, wiadomości o baterii</li>
<li><a href="https://claude.ai/chat/Sprzet-i-porty">Sprzęt i porty</a>: który silnik i matryca jest na którym porcie</li>
<li><a href="https://claude.ai/chat/Dodawanie-komend-i-hubow">Dodawanie komend i hubów</a>: jak coś dopisać</li>
<li><a href="https://claude.ai/chat/Bateria">Bateria</a>: sygnalizacja i pomiar progów</li>
<li><a href="https://claude.ai/chat/AI-i-glos">AI i głos</a>: Gemini i synteza mowy</li>
<li><a href="https://claude.ai/chat/Bezpieczenstwo">Bezpieczeństwo</a>: zasady przed pierwszym ruchem</li>
<li><a href="https://claude.ai/chat/Testowanie-i-problemy">Testowanie i problemy</a>: lista kontrolna i typowe błędy</li>
</ul>
<p>Dokumenty techniczne są też w folderze <code>documentation/</code> w repozytorium.</p></body></html># Robot humanoidalny LEGO SPIKE Prime

Budujemy robota humanoidalnego z LEGO SPIKE Prime. Każda część robota ma własny hub z własnym programem (Pybricks), a hub główny wysyła komendy i pilnuje baterii. Komputer ma docelowo dołożyć rozmowę z AI i głos.

*Stan na 13 grudnia 2026 (commit `674dd27`).*

## W liczbach

| | |
|---|---|
| Huby w kodzie | 5 (główny, klatka, głowa, prawe ramię, lewe ramię) + 2 planowane (nogi) |
| Pliki Python | 8 (`main.py`, 4 programy w `Huby/`, szablon, 2 pliki w `ai/`) |
| Linijki Python | 923 (w tym 618 linijek kodu, bez pustych i samych komentarzy) |
| Dokumentacja | 328 linijek w plikach `.md` w repo + ta wiki |
| Silniki przypisane do portów w kodzie | 12 (README deklaruje 15) |
| Emocje na twarzy 6x6 | 15 wzorów (4 matryce 3x3) |
| Komendy | 2 zaimplementowane: STOP i gest (kody 2-9 wolne) |

## Jak to działa

```
 Hub główny (kanał 0)  --- komendy --->  klatka (1), głowa (2), prawe ramię (3), lewe ramię (4)
        ^                                                |
        +---------- napięcie baterii (mV) ---------------+
```

Huby rozmawiają przez Bluetooth (`BLERadio`), bez parowania. Hub główny reaguje na przyciski (lewy = STOP, prawy = gest 1) i pokazuje światłem **najniższą** baterię ze wszystkich hubów: zielone, żółte (niska albo brak danych), czerwone (krytyczna).

## Gdzie jesteśmy

| Obszar | Stan |
|---|---|
| Komunikacja hub główny - moduły | jest w kodzie |
| Przyciski i komendy (STOP, gest) | jest w kodzie |
| Monitorowanie baterii | jest w kodzie, progi 7500 / 7000 mV są robocze |
| STOP zatrzymuje silniki | jest w kodzie (`hold()` / `stop()`), **nie sprawdzone na robocie** |
| Mapa portów | spisana z kodu, nie sprawdzona na robocie |
| Emocje na twarzy | wzory są, ale nie ma jeszcze komendy, która je pokazuje |
| Gesty i ruchy rąk | brak |
| AI (Gemini) i głos | szkielet, **niepodłączony do hubów** |
| Nogi (kanały 5 i 7) | brak |
| Potwierdzenia komend, watchdog | brak |
| Testy na prawdziwym robocie | brak |

Plan etapów: **1.** mowa, twarz, obrót tułowia i ruch rękami, **2.** chwytanie i nogi, **3.** chodzenie. Jesteśmy na początku etapu 1.

## Kanały

| Kanał | Moduł | Plik |
|---:|---|---|
| 0 | Hub główny | `main.py` |
| 1 | Klatka piersiowa | `Huby/chest.py` |
| 2 | Głowa | `Huby/head.py` |
| 3 | Prawe ramię | `Huby/right_arm.py` |
| 4 | Lewe ramię | `Huby/left_arm.py` |
| 5 | Prawa noga | do przygotowania |
| 6 | Wszystkie huby (adres w komendzie) | |
| 7 | Lewa noga | do przygotowania |

## Szybki start

1. Zainstaluj Pybricks na każdym hubie.
2. Wgraj do każdego huba jego plik (patrz tabela wyżej).
3. Uruchom moduły, potem hub główny.
4. W terminalu głównego huba sprawdź `Najniższe napięcie: ... mV`.
5. Przetestuj przyciski **bez podłączonych silników**.

Szczegóły: [[Pierwsze kroki](https://claude.ai/chat/Pierwsze-kroki)](Pierwsze-kroki).

## Najważniejsze zasady

- Zanim ruszą silniki, przeczytajcie [[Bezpieczeństwo](https://claude.ai/chat/Bezpieczenstwo)](Bezpieczenstwo). STOP **nie zastępuje** odcięcia zasilania.
- Pierwsze testy ruchu na stojaku, z małym zakresem i prędkością.
- Klucza API do AI nie wpisujemy do kodu ani do repo.

## Następne kroki

1. Sprawdzić na robocie porty, kierunki obrotu i zakresy ruchu silników.
2. Przetestować STOP na prawdziwych hubach i dodać niezależne odcięcie zasilania.
3. Zmierzyć prawdziwe progi baterii.
4. Podpiąć emocje pod komendę i zaprogramować pierwsze gesty.
5. Dodać watchdog (wykrycie utraty łączności).
6. Połączyć moduł AI z hubem głównym.

## Spis stron

- [[Architektura](https://claude.ai/chat/Architektura)](Architektura): jak jest zbudowane oprogramowanie
- [[Pierwsze kroki](https://claude.ai/chat/Pierwsze-kroki)](Pierwsze-kroki): instalacja Pybricks, wgrywanie programów, pierwszy test
- [[Komunikacja](https://claude.ai/chat/Komunikacja)](Komunikacja): kanały, komendy, wiadomości o baterii
- [[Sprzęt i porty](https://claude.ai/chat/Sprzet-i-porty)](Sprzet-i-porty): który silnik i matryca jest na którym porcie
- [[Dodawanie komend i hubów](https://claude.ai/chat/Dodawanie-komend-i-hubow)](Dodawanie-komend-i-hubow): jak coś dopisać
- [[Bateria](https://claude.ai/chat/Bateria)](Bateria): sygnalizacja i pomiar progów
- [[AI i głos](https://claude.ai/chat/AI-i-glos)](AI-i-glos): Gemini i synteza mowy
- [[Bezpieczeństwo](https://claude.ai/chat/Bezpieczenstwo)](Bezpieczenstwo): zasady przed pierwszym ruchem
- [[Testowanie i problemy](https://claude.ai/chat/Testowanie-i-problemy)](Testowanie-i-problemy): lista kontrolna i typowe błędy

Dokumenty techniczne są też w folderze `documentation/` w repozytorium.