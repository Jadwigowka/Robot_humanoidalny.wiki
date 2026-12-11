<html><head></head><body><h1>AI i głos</h1>
<p>Folder <code>ai/</code> zawiera program na komputerze, który ma pozwolić rozmawiać z robotem i wydawać mu polecenia głosem lub tekstem. <strong>To wczesny szkielet: nie jest jeszcze połączony z hubami.</strong></p>
<h2>Pliki</h2>

Plik | Co robi
-- | --
ai/ai.py | rozmowa z modelem Gemini (gemini-robotics-er-2-preview), model może wywoływać funkcje rusz_robota i zatrzymaj_robota
ai/text_to_speech.py | czyta odpowiedzi na głos (biblioteka pyttsx3), wywołanie: TTS.say("tekst")


<h2>Uruchomienie na komputerze</h2>
<ol>
<li>Zainstalujcie biblioteki:</li>
</ol>
<pre><code>pip install google-genai pyttsx3
</code></pre>
<ol start="2">
<li>Ustawcie klucz API w zmiennej środowiskowej <code>GEMINI_API_KEY</code>:
<ul>
<li>Linux / macOS: <code>export GEMINI_API_KEY="twoj_klucz"</code></li>
<li>Windows (PowerShell): <code>$env:GEMINI_API_KEY="twoj_klucz"</code></li>
</ul></li>
<li>Uruchamiajcie programy z folderu <code>ai/</code> (importy zakładają, że pliki są obok siebie).</li>
</ol>
<p><strong>Nigdy nie wpisujcie klucza do kodu ani nie wrzucajcie go do repozytorium.</strong> Obecnie kod czyta go ze zmiennej środowiskowej i tak ma zostać.</p>
<h2>Czego jeszcze brakuje</h2>
<ul>
<li>Funkcje <code>rusz_robota</code> i <code>zatrzymaj_robota</code> są puste (<code>pass</code>). W <code>obsluz_komende</code> są miejsca na kod ruchu.</li>
<li>Nie ma jeszcze połączenia komputer - hub główny. <code>main.py</code> na razie reaguje tylko na przyciski. Trzeba ustalić, jak komputer przekaże komendę hubowi głównemu (np. przez Bluetooth) i jakie komendy z tabeli odpowiadają funkcjom modelu.</li>
<li>Rozpoznawanie mowy (mikrofon) nie jest dodane.</li>
</ul>
<h2>Zasady bezpieczeństwa</h2>
<p>Model językowy nie może być jedyną warstwą bezpieczeństwa. Fizyczne odcięcie zasilania i przycisk STOP na hubie głównym muszą działać niezależnie od AI. Patrz <a href="https://claude.ai/chat/Bezpieczenstwo">Bezpieczeństwo</a>.</p></body></html># AI i głos

Folder `ai/` zawiera program na komputerze, który ma pozwolić rozmawiać z robotem i wydawać mu polecenia głosem lub tekstem. **To wczesny szkielet: nie jest jeszcze połączony z hubami.**

## Pliki

| Plik | Co robi |
|---|---|
| `ai/ai.py` | rozmowa z modelem Gemini (`gemini-robotics-er-2-preview`), model może wywoływać funkcje `rusz_robota` i `zatrzymaj_robota` |
| `ai/text_to_speech.py` | czyta odpowiedzi na głos (biblioteka `pyttsx3`), wywołanie: `TTS.say("tekst")` |

## Uruchomienie na komputerze

1. Zainstalujcie biblioteki:

```
pip install google-genai pyttsx3
```

2. Ustawcie klucz API w zmiennej środowiskowej `GEMINI_API_KEY`:
   - Linux / macOS: `export GEMINI_API_KEY="twoj_klucz"`
   - Windows (PowerShell): `$env:GEMINI_API_KEY="twoj_klucz"`
3. Uruchamiajcie programy z folderu `ai/` (importy zakładają, że pliki są obok siebie).

**Nigdy nie wpisujcie klucza do kodu ani nie wrzucajcie go do repozytorium.** Obecnie kod czyta go ze zmiennej środowiskowej i tak ma zostać.

## Czego jeszcze brakuje

- Funkcje `rusz_robota` i `zatrzymaj_robota` są puste (`pass`). W `obsluz_komende` są miejsca na kod ruchu.
- Nie ma jeszcze połączenia komputer - hub główny. `main.py` na razie reaguje tylko na przyciski. Trzeba ustalić, jak komputer przekaże komendę hubowi głównemu (np. przez Bluetooth) i jakie komendy z tabeli odpowiadają funkcjom modelu.
- Rozpoznawanie mowy (mikrofon) nie jest dodane.

## Zasady bezpieczeństwa

Model językowy nie może być jedyną warstwą bezpieczeństwa. Fizyczne odcięcie zasilania i przycisk STOP na hubie głównym muszą działać niezależnie od AI. Patrz [[Bezpieczeństwo](https://claude.ai/chat/Bezpieczenstwo)](Bezpieczenstwo).