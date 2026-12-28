# 2% najbogatszych i 98% reszty świata

Interaktywny globus: gdzie mieszkają najbogatsze 2% dorosłych świata i jaką część majątku mają poszczególne kraje. Lata 1995-2025, dwa przeliczenia (kurs rynkowy i parytet siły nabywczej), cztery języki (PL, EN, DE, ES).

**Zobacz online:** otwórz stronę z GitHub Pages tego repozytorium (link w sekcji „About” po prawej).

## Dane
- Źródło: [World Inequality Database](https://wid.world) (paczka danych z 18.12.2026, lata 1995-2025).
- Majątek netto dorosłych (20+), majątek pary dzielony po równo.
- Dwa przeliczenia na USD: kurs rynkowy oraz parytet siły nabywczej (PPP). Kwoty w cenach i kursach z 2025 r., więc są porównywalne w czasie.
- Wynik (2025, kurs rynkowy): 2% dorosłych (111 mln osób, majątek od ok. 839 tys. USD) ma 52,5% majątku świata. W PPP: 45,5%.

## Metoda
1. Dla każdego z 216 krajów i każdego roku: 127 grup percentylowych dorosłych (średni majątek i próg wejścia).
2. Wszystkie grupy świata w jednym rankingu. W grupie rozkład między progami, w najwyższej rozkład Pareto.
3. Próg globalny dobrany tak, by powyżej było dokładnie 2% dorosłych świata. Osobno dla każdego roku i przeliczenia.

## Walidacja
Porównanie z oficjalnymi agregatami świata WID (WO-MER i WO-PPP) dla każdego roku 1995-2025:
ludność i liczba dorosłych zgodne, udział top 2% / 1% / 10% w majątku różni się o mniej niż 1 punkt procentowy.
W PPP średni majątek zgadza się co do dolara. Przy kursie rynkowym dla lat przed 2025 średnia WID jest do ok. 10% wyższa,
bo przeliczam wszystkie lata po kursie z 2025 r., a seria światowa WID używa innego przeliczenia.

## Narzędzia
Python (obliczenia), d3.js, topojson, granice krajów Natural Earth 1:50m. Interfejs przygotowany z pomocą agenta AI (Hermes).
