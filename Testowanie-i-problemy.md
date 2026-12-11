<html><head></head><body><h1>Testowanie i typowe problemy</h1>
<h2>Lista kontrolna testu komunikacji (bez silników)</h2>
<ul>
<li>[ ] każdy hub ma właściwy plik i właściwy <code>MOJ_KANAL</code>,</li>
<li>[ ] uruchomione moduły, potem <code>main.py</code>,</li>
<li>[ ] w terminalu głównego huba widać <code>Najniższe napięcie: ... mV</code>,</li>
<li>[ ] światło głównego huba jest zielone,</li>
<li>[ ] prawy przycisk: moduły piszą <code>Odebrano gest: 1</code>,</li>
<li>[ ] lewy przycisk: moduły piszą o STOP,</li>
<li>[ ] wyłączenie jednego modułu: hub główny zaświeca żółte i pisze <code>Brak aktualnych danych z kanału: X</code>,</li>
<li>[ ] po restarcie modułu nie wykonuje starej komendy.</li>
</ul>
<h2>Typowe problemy</h2>

Objaw | Możliwa przyczyna
-- | --
Hub w ogóle nie startuje i w terminalu jest błąd NameError | brakuje importu (np. Motor, Port), albo literówka w nazwie
IndentationError | pusta funkcja bez ciała (wpiszcie pass albo kod)
Hub główny pisze Brak aktualnych danych z kanału: 3 | moduł 3 wyłączony, ma zły MOJ_KANAL, albo jest za daleko
Dwa moduły "udają" ten sam | w obu jest ten sam MOJ_KANAL
Światło żółte mimo naładowanej baterii | któryś moduł nie nadaje, albo napięcie chwilowo spadło pod obciążeniem
Komendy czasem nie docierają | Bluetooth broadcast nie ma potwierdzeń. Spróbujcie bliżej, bez komputera podłączonego do huba głównego
Moduł nie reaguje na pierwszą komendę po restarcie huba głównego | numer komendy zbiegł się z zapamiętanym. Naciśnijcie przycisk jeszcze raz


<h2>Wskazówki</h2>
<ul>
<li>Testujcie każdy kanał osobno.</li>
<li>Jeśli odbiór jest niestabilny, uruchomcie huby bez połączenia z komputerem. Dokumentacja Pybricks ostrzega, że odbiór jest mniej niezawodny, gdy hub jest jednocześnie połączony z komputerem.</li>
<li>Kod można sprawdzić składniowo na komputerze, ale Bluetooth, światła, przyciski i bateria wymagają prawdziwych hubów.</li>
</ul></body></html>