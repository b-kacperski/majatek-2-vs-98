# 2% najbogatszych i 98% reszty świata

Interaktywny globus: gdzie mieszkają najbogatsze 2% dorosłych świata i jaką część majątku mają poszczególne kraje.

**Zobacz online:** otwórz stronę z GitHub Pages tego repozytorium (link w sekcji „About” po prawej).

## Dane
- Źródło: [World Inequality Database](https://wid.world) (paczka danych z 18.12.2026, rok 2025).
- Majątek netto dorosłych (20+), majątek pary dzielony po równo, USD po kursie rynkowym.
- Wynik: 2% dorosłych (111 mln osób, majątek od ok. 839 tys. USD) ma 52,5% majątku świata.

## Metoda
1. Dla każdego z 216 krajów: 127 grup percentylowych dorosłych (średni majątek i próg wejścia).
2. Wszystkie grupy świata w jednym rankingu. W grupie rozkład między progami, w najwyższej rozkład Pareto.
3. Próg globalny dobrany tak, by powyżej było dokładnie 2% dorosłych świata.

## Walidacja
Porównanie z oficjalnym agregatem świata WID (WO-MER, 2025): ludność, liczba dorosłych i średni majątek
zgodne co do jednostki, udział top 2% / 1% / 10% w majątku różni się o mniej niż 0,3 punktu procentowego.

## Narzędzia
d3.js, topojson, granice krajów Natural Earth 1:50m. Interfejs przygotowany z pomocą agenta AI (Hermes).
