# Somewhere, right now.

**10-minute walks around the world.** Prototyp do testów wewnętrznych.

Ulica (Google Street View, na wysokości oczu), lokalne radio na żywo i opcjonalna kamera LIVE, zawsze z tego samego miasta.

## Dwa tryby

Spacer jest trybem głównym. Pierwszy ekran daje dwa wejścia: „Take me on a 10-minute walk” (wyróżnione, trasa wylosowana z góry i widoczna w panelu) i „Just wander somewhere”. Google ładuje widok ulicy dopiero po wyborze.

Losowanie jest rozdzielone wg trybu: w spacerze „Take me on another walk” losuje tylko trasy (najpierw niewidziane, z innego miasta), w snuciu się „Take me somewhere else” losuje tylko miejsca.

**Pasek pod ulicą (30.11):** okrągły play/pauza, przycisk losowania („Another walk” w spacerze, „Somewhere else” w snuciu się) i jeden „Browse”. Browse otwiera panel z zakładkami Walks (domyślna) i Places; obie listy są podzielone na kontynenty, miasto jest pierwsze, a kraj to mała etykieta obok. Pod obrazem: miasto, etykieta kraju i sama ulica (bez województwa). Data zdjęcia jest w rogu obrazu.

1. **Choose a walk – 10-minute walks (wycieczka zorganizowana).** Trasa od A do B, około 10 minut, kilka przystanków.
   - Czołówka (od 30.11) przed każdym spacerem, także po „Up next”: na przyciemnionym pierwszym kadrze, który bardzo wolno się obraca, pojawiają się kolejno miasto z krajem i czasem lokalnym, duży tytuł „skąd → dokąd”, intro przewodnika, przystanki rysowane jeden po drugim i „X minutes · N stops”. Radio z tego miasta gra pod spodem ciszej (40% głośności) i rośnie, gdy ruszamy. Po wyborze kliknięciem spacer rusza sam po ~14 s (14,4 s) (cienki pasek odlicza), „Start now” od razu; z linku i po „Walk again” czołówka czeka na „Start the walk”. Przy prefers-reduced-motion wszystko pojawia się od razu i bez obrotu. Bez dodatkowych wywołań Google (tło to panorama, która i tak się ładuje).
   - Na każdym przystanku: postój, powolne rozejrzenie się dookoła i 2–3 zdania przewodnika (ostatnie zapowiada następny przystanek). Pisany tekst, bez lektora, bo gra radio.
   - Na końcu: finał i propozycja kolejnej trasy.
   - Między przystankami szybszy krok. Kliknięcie przystanku na timeline: szybki marsz do niego (bez teleportu).
   - Jeden timeline: na górze obrazu cienki pasek postępu z kropką na każdy przystanek (wg odległości na trasie). Kropki tylko informują (nazwa i opis po najechaniu, z klawiatury lub po dotknięciu); kliknięcie nigdzie nie przenosi (od 30.11, przeskok nie działał). Tylko przy pasku na obrazie (od 30.11 już nie w panelu ani obok przycisków): „Stop 2 of 4 · nazwa” albo „Next: …”. Pasek pokazuje prawdę: przystanek jest „tu”, dopiero gdy faktycznie do niego doszliśmy, „odwiedzony” po odejściu, a przystanek, do którego ulice nie prowadzą, jest oznaczony jako pominięty.
   - Forma TV: w drodze do ostatniego przystanku w górnym rogu obrazu pojawia się „Up next” (kolejny spacer). Po finale rusza odliczanie 25 s z „Go now” i „Stay here” (także przeciągnięcie widoku zatrzymuje odliczanie; przy ukrytej karcie odliczanie czeka). Potem obraz i radio łagodnie gasną, a nowe miasto wchodzi z własnym radiem. Jeśli radio było wyłączone, zostaje wyłączone.
   - Cała trasa jest planowana z góry, gdy czytasz kartę startową: każdy odcinek to przeszukanie połączeń między zdjęciami Google, a kolejny odcinek liczy się od końca poprzedniego. Spacer idzie wyłącznie po tej trasie, bez zgadywania.
   - Odcinek kończy się tam, skąd przystanek widać (do ~35 m), a jeśli następny odcinek zaczynałby się od zawracania, przystanek jest „na rogu”; nie ma wchodzenia w boczną uliczkę i wracania.
   - Kroki tam i z powrotem są karane w planowaniu (bez zygzaków); gdzie zdjęcia się urywają (plac, park), plan przeskakuje do najbliższego zdjęcia dalej zamiast zawracać.
2. **Choose a place – snucie się.** Bez trasy, zegara i celu: ulica, nazwa miejsca, czas lokalny, radio. Wolne tempo, co kilka kroków spokojne spojrzenie w bok. Rzadkie, małe notki (Wikipedia), które same znikają. Spacer trwa, aż klikniesz „Take me somewhere else”. Na obrazie tylko dyskretnie: nazwa ulicy i czas „X min here”. Przeglądarka pamięta odwiedzone punkty startu (localStorage, bez kont) i wybiera niewidziany; gdy wszystkie są widziane, ten sprzed najdłuższego czasu.

**Ekran (30.11):** prawy panel w kolejności: opis trasy, radio, czas i pogoda (mniejsze, z ikonkami), mapa (domyślnie rozwinięta na komputerze, zwinięta na telefonie; da się zwinąć). Pomarańcz tylko dla akcji i postępu, etykiety są szare. Pod ulicą rząd „Recommended walks”: 3–4 karty tylko ze spacerami (zdjęcie w stałym kadrze 2:1 przycinane bez względu na proporcje, pełny tytuł, miasto z etykietą kraju w jednej linii, czas jako plakietka na zdjęciu), najpierw nowe (plakietka „New”, pole `isNew` w `ROUTES`), potem niewidziane w tej przeglądarce; to nasz wybór, nie statystyka popularności. Ten sam rząd jest w trybie snucia się, bo spacer ma priorytet. Link „All walks” otwiera listę spacerów.

## Próba: płynniejszy spacer (`?smooth=1`, od 30.11)

Tylko z `?smooth=1` w adresie, np. `index.html?walk=gliwice-oldtown&smooth=1`; bez tego wszystko działa po staremu, żeby dało się porównać. Street View to osobne zdjęcia co kilka metrów, więc filmu z tego nie będzie; męczy przede wszystkim rytm „obrót, bezruch, skok, bezruch” (pomiar: ok. 70% czasu obraz stał). W próbie kamera nigdy nie stoi:

- wzrok cały czas lekko dryfuje (dwie wolne fale, ±3°), także w trakcie kroku (1.12: usunięty „najazd” zoomem, bo jego cofanie dawało skok przy każdym kroku);
- głowa skręca w stronę marszu płynnie i bez przerwy (maks. 28°/s), zamiast szybkiego obrotu tuż przed każdym krokiem (1.12, Paweł: „skok w lewo lub prawo”); tylko na prawdziwym rogu (>35°) krok czeka chwilę na obrót;
- szybsze kroki między przystankami (1.12, Paweł: „dla zabicia nudy”): bez pauzy na obrót, przejście Google zwolnione mniej (0,75 zamiast 0,6), odstęp kroku ×0,72 (min. 2,3 s); dłuższe postoje na przystankach, żeby spacer dalej trwał ok. 10 min;
- między przystankami co 16–26 s spojrzenie w bok (22–38°, ok. 6,5 s) bez zatrzymywania się;
- strzałki Google i nazwy ulic malowane na jezdni są niewidoczne (strzałki dalej działają);
- przełączenie zdjęcia bez przejścia Google (luka w zdjęciach) = krótkie przyciemnienie zamiast twardego cięcia;
- lekka „filmowa” korekta samego zdjęcia (bez logo i atrybucji) i delikatna winieta;
- planowanie trasy karze zmianę daty zdjęć między krokami (lato/zima, inne światło). W Gliwicach nic nie zmieniło: zostają dwa krótkie odcinki starszych zdjęć (2022, 2024), bo innej drogi nie ma.

Bez dodatkowych wywołań Google, nic nie jest zapisywane. Przy prefers-reduced-motion: bez dryfu i spojrzeń (zostaje przyciemnienie). Do sprawdzenia przed włączeniem dla wszystkich: czy korekta kolorów zdjęć jest zgodna z warunkami Google (łatwo ją wyłączyć jedną linią CSS).

## Pliki

- `index.html` – cała aplikacja (miasta, trasy, silnik spaceru, radio, mapa).
- `stories.js` – teksty przewodnika do tras (intro, przystanki, finał). Klucz = `id` trasy, przystanki w kolejności marszu.
- `wander.html`, `walk.html` – przekierowania na stronę główną (stare wersje są w historii git).

## Dodawanie trasy

1. W `index.html` dopisz trasę do `ROUTES`: przystanki z nazwą i artykułem Wikipedii (`wiki`), współrzędne sprawdzone w Wikipedii i przy zdjęciach Google. Start musi być na ulicy, nie w środku budynku.
2. W `stories.js` dopisz intro, po jednym tekście na każdy nazwany przystanek i finał.
3. Tempo i postoje liczą się same tak, żeby spacer trwał około 10 minut.

## Klucz i koszty

Klucz Google Maps jest wbudowany w stronę (`BUILT_IN_KEY` w `index.html`), więc nikt nie musi go wpisywać. To klucz przeglądarkowy, z natury widoczny dla każdego, dlatego jest ograniczony do `pawelgra.github.io`. Google liczy otwarcie widoku ulicy, nie kroki; strona ma limit spacerów na dzień i miesiąc w przeglądarce.
