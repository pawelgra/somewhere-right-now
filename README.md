# Somewhere, right now.

**10-minute walks around the world.** Prototyp do testów wewnętrznych.

Ulica (Google Street View, na wysokości oczu), lokalne radio na żywo i opcjonalna kamera LIVE, zawsze z tego samego miasta.

## Dwa tryby

1. **Choose a walk – 10-minute walks (wycieczka zorganizowana).** Trasa od A do B, około 10 minut, kilka przystanków.
   - Karta startowa: czas, liczba przystanków, 2 zdania zapowiedzi.
   - Na każdym przystanku: postój, powolne rozejrzenie się dookoła i 2–3 zdania przewodnika (ostatnie zapowiada następny przystanek). Pisany tekst, bez lektora, bo gra radio.
   - Na końcu: finał i propozycja kolejnej trasy.
   - Między przystankami szybszy krok. Kliknięcie przystanku na timeline: szybki marsz do niego (bez teleportu).
   - Odcinek do następnego przystanku jest planowany z góry podczas postoju (przeszukanie połączeń między zdjęciami Google), więc przewodnik nie kręci się w kółko.
2. **Choose a place – snucie się.** Bez trasy, zegara i celu: ulica, nazwa miejsca, czas lokalny, radio. Wolne tempo, co kilka kroków spokojne spojrzenie w bok. Rzadkie, małe notki (Wikipedia), które same znikają. Spacer trwa, aż klikniesz „Take me somewhere else”.

## Pliki

- `index.html` – cała aplikacja (miasta, trasy, silnik spaceru, radio, mapa).
- `stories.js` – teksty przewodnika do tras (intro, przystanki, finał). Klucz = `id` trasy, przystanki w kolejności marszu.
- `wander.html`, `walk.html` – przekierowania na stronę główną (stare wersje są w historii git).

## Dodawanie trasy

1. W `index.html` dopisz trasę do `ROUTES`: przystanki z nazwą i artykułem Wikipedii (`wiki`), współrzędne sprawdzone w Wikipedii i przy zdjęciach Google. Start musi być na ulicy, nie w środku budynku.
2. W `stories.js` dopisz intro, po jednym tekście na każdy nazwany przystanek i finał.
3. Tempo i postoje liczą się same tak, żeby spacer trwał około 10 minut.

## Klucz i koszty

Klucz Google Maps nie jest zapisany w kodzie. Strona prosi o niego przy pierwszym otwarciu i trzyma go tylko w przeglądarce. Klucz jest ograniczony do `pawelgra.github.io`. Google liczy otwarcie widoku ulicy, nie kroki; strona ma limit spacerów na dzień i miesiąc w przeglądarce.
