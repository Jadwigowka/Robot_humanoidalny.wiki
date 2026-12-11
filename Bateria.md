<html><head></head><body><h1>Bateria</h1>
<h2>Jak to działa</h2>
<p>Każdy moduł nadaje napięcie swojej baterii (w mV). Hub główny bierze <strong>najniższe</strong> napięcie ze wszystkich hubów i pokazuje je światłem:</p>

Światło | Znaczenie | Napięcie
-- | -- | --
zielone | wszystko dobrze | 7500 mV lub więcej
żółte | bateria niska (+ pisk) albo któryś moduł nie nadaje | poniżej 7500 mV
czerwone | bateria krytyczna (+ wyższy pisk) | poniżej 7000 mV


<p>Pisk powtarza się co ok. 30 sekund, dopóki jest źle. Każdy moduł pokazuje też swój stan własnym światłem.</p>
<h2>Progi są zgadnięte</h2>
<p>Wartości 7500 i 7000 mV to wartości robocze, <strong>nie pomiary</strong>. Trzeba je sprawdzić na waszych hubach i bateriach. Progi są w stałych <code>NISKIE_NAPIECIE_MV</code> i <code>KRYTYCZNE_NAPIECIE_MV</code> w każdym pliku (w <code>main.py</code> i w <code>Huby/*.py</code>), więc zmiana wymaga poprawienia wszystkich.</p>
<h2>Jak zmierzyć (propozycja)</h2>
<ol>
<li>Naładujcie baterię do pełna.</li>
<li>Wgrajcie na hub taki program i patrzcie w terminalu Pybricks Code:</li>
</ol>
<pre><code class="language-python">from pybricks.hubs import PrimeHub
from pybricks.tools import wait

hub = PrimeHub()
while True:
    print(hub.battery.voltage())
    wait(10000)    # co 10 sekund
</code></pre>
<ol start="3">
<li>Notujcie napięcie co kilka minut, najlepiej przy <strong>typowym obciążeniu</strong> (z poruszającymi się silnikami). Pod obciążeniem napięcie chwilowo spada, więc na pustym hubie wyjdą za wysokie wartości.</li>
<li>Zapiszcie, przy jakim napięciu hub się wyłącza, i ustawcie próg <strong>niski</strong> z zapasem (żeby zdążyć skończyć pracę), a <strong>krytyczny</strong> tak, by zostało jeszcze trochę czasu na bezpieczne zatrzymanie robota.</li>
<li>Wpiszcie wyniki do tej strony i do <code>documentation/Bezpieczenstwo.md</code>.</li>
</ol>
<h2>Znane zachowanie</h2>
<p>Przy ruszaniu silników światło może na chwilę zmienić kolor, bo napięcie chwilowo spada. Jeśli tak się dzieje przy sprawnej baterii, progi są za wysokie albo trzeba uśrednić odczyty.</p></body></html>