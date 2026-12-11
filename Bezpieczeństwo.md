# Bezpieczeństwo

## Aktualny stan

Komenda STOP jest odbierana przez moduły, ale **nie można jej jeszcze traktować jako awaryjnego zatrzymania**: zatrzymuje tylko silniki, które są przypisane w programie danego huba (na razie klatka), a Bluetooth broadcast nie daje potwierdzenia dostarczenia.

## Wymagane przed każdym ruchem

1. **Niezależne odcięcie zasilania**: łatwo dostępne i działające bez Bluetooth.
2. **STOP w każdym module**: zatrzymujący wszystkie silniki huba.
3. **Watchdog**: wykrycie utraty komunikacji i przejście w bezpieczny stan.
4. **Limity ruchu**: kąta, prędkości i przyspieszenia dopasowane do mechaniki.
5. **Testy bez obciążenia**: pierwsze uruchomienia przy zabezpieczonym robocie i małym zakresie ruchu (np. na stojaku).
6. **Kontrola mechaniczna**: luzy, przewody, miejsca zakleszczenia, stabilność.

## Lista kontrolna przed pierwszym uruchomieniem silników

- [ ] wiemy, który silnik jest na którym porcie (`documentation/Sprzet.md`),
- [ ] wiemy, w którą stronę kręci się każdy silnik (znak dodatni),
- [ ] robot stoi na stojaku albo ma zabezpieczone ruchome części,
- [ ] ktoś stoi przy zasilaniu i może je odciąć,
- [ ] zaczynamy od małego kąta i małej prędkości,
- [ ] STOP przetestowany na hubach, na których są silniki.

## Baterie

Progi 7500 mV i 7000 mV są robocze i wymagają pomiarów. Patrz [[Bateria](https://claude.ai/chat/Bateria)](Bateria).

## AI

Polecenia z modelu językowego traktujemy jak każde inne polecenie: muszą przejść przez te same ograniczenia ruchu. Zobacz [[AI i głos](https://claude.ai/chat/AI-i-glos)](AI-i-glos).