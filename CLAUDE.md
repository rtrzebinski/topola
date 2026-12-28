# Genealogia rodziny Trzebińskich

## Cel projektu
Poszukiwanie i dokumentowanie moich przodków. Właściciel projektu: **Robert Trzebiński** (`@I0000@` w pliku GEDCOM).

## Struktura
- `Untitled_1.ged` – baza danych genealogicznych (GEDCOM 5.5.1, eksport z Gramps, UTF-8, język polski).
- `doc/` – znalezione dokumenty (akty, księgi parafialne, skany itp.), czasem także zrzuty ekranu.
- `doc/<nazwa_skanu>.txt` – analiza (OCR i odczyt) każdego dokumentu w osobnym pliku tekstowym o takiej samej nazwie
  jak skan, np. `1834_10_05_trzybinski_mateusz_akt_malzenstwa_28.jpg` i `1834_10_05_trzybinski_mateusz_akt_malzenstwa_28.txt`
  (także dla zrzutów ekranu, np. `..._indeks_psnc.png` i `..._indeks_psnc.txt`). Przy OCR nowych dokumentów lub
  poprawianiu odczytów **zawsze twórz/aktualizuj odpowiedni plik** (zwykły tekst, punkty oznaczaj myślnikiem `-`, nie
  kropkami `•`, linie zawijaj na 100 znakach; pierwsza linia: data, miejsce, typ i numer aktu, druga: „dotyczy: ...”).
  Przy terminach łacińskich (np. *iuvenis*, *mediastinus*) zawsze podawaj w nawiasie znaczenie po polsku.
  Pliki analizy opisują wyłącznie treść dokumentu, bez odniesień do `Untitled_1.ged`; rozbieżności z bazą GED
  zapisuj w `historia_poszukiwan.txt`.
- Nazewnictwo skanów w `doc/`: `YYYY_MM_DD_nazwisko_imie_typ_numer.jpg` (data jak w akcie), bez polskich znaków.
  Nazwisko w nazwie pliku to zawsze nazwisko rodowe (panieńskie) osoby, której dotyczy akt, także dla zamężnych
  kobiet (np. `mendycka_agnieszka`, nie `staniszewska_agnieszka`).
  Typy dokumentów (jednolicie w nazwach plików, analizie, tytułach `SOUR` i notatkach): `akt_urodzenia` (także gdy
  odnotowuje chrzest), `akt_malzenstwa`, `akt_zgonu`. W tekście: „akt urodzenia”, „akt małżeństwa”, „akt zgonu”.
- `inne/` – materiały niebędące aktami ani nagrobkami (np. odręczne drzewa rodzinne, notatki rodzinne). Nazwa:
  `YYYY_MM_DD_autor_opis.jpg` (data zdjęcia/powstania, nazwisko i imię autora, krótki opis), plus `.txt` z
  transkrypcją (niepewności `[?]`, wpisy dopisane później oznaczone). W GED komplet `SOUR`/`OBJE`/`NOTE` jak dla
  `doc/`; dane z takich źródeł to relacje rodzinne, więc nowe informacje oznaczaj `[?]` w notatkach.
- `nagrobki/` – zdjęcia nagrobków, jedno zdjęcie = jeden grób (osobno od `doc/`). Nazwa pliku:
  `YYYY_MM_DD_nazwisko_imie_N.jpg`, gdzie data, nazwisko (rodowe) i imię dotyczą najstarszej osoby na grobie
  (o najwcześniejszym zgonie; data zgonu z nagrobka), a `N` to kolejny numer zdjęcia tego samego grobu (1, 2, ...).
  Gdy znamy tylko rok lub miesiąc, skracamy datę (`YYYY` lub `YYYY_MM`). Bez polskich znaków, małe litery.
  Każde zdjęcie ma plik `.txt` o tej samej nazwie (formatowanie jak w `doc/`): pierwsza linia – miejscowość,
  cmentarz, ewentualnie kwatera/rząd/numer grobu (jeśli znane); druga – „dotyczy: ...” ze wszystkimi osobami na
  grobie; dalej dla każdej osoby imię, nazwisko, daty jak na nagrobku (niepewności `[?]`), na końcu dosłowny tekst
  napisów i data zdjęcia, jeśli znana. W GED obowiązuje ten sam komplet `SOUR`/`OBJE`/`NOTE` co dla dokumentów
  (`BURI`/`DEAT` z `PLAC` cmentarza). Nagrobek jest mniej wiarygodny niż akt: rozbieżności z GED opisuj w
  `historia_poszukiwan.txt`.
  Workflow: użytkownik podaje ścieżkę do zdjęcia nagrobka. Dla każdej: skopiuj do `nagrobki/` pod właściwą nazwą
  (oryginał zostaw), odczytaj napisy i utwórz `.txt`, porównaj z `Untitled_1.ged`, zaproponuj zmiany w GED
  (zgodnie z zasadami GED poniżej, przed edycją), a po akceptacji dodaj `SOUR`/`OBJE`/`NOTE` tam, gdzie ma to sens.
- Pozostałe pliki (`index.html`, `static/`, `asset-manifest.json`, `readme.MD`) to przeglądarkowy widok drzewa
  (Topola), nie edytuj ich bez potrzeby.

## Typowe zadania
- OCR dokumentów z `doc/` i odczyt ich treści (polski, niemiecki, rosyjski, łacina kościelna).
- Aktualizacja `Untitled_1.ged` na podstawie odczytanych dokumentów.
- Szukanie przodków i dokumentów, które ich dotyczą; sugerowanie dalszych kroków poszukiwań.
- Preferowana kolejność poszukiwań: najpierw wyszukiwarki indeksowe (Geneteka, indeks PSNC/Poznań Project,
  szukajwarchiwach.gov.pl, FamilySearch), a dopiero po znalezieniu numeru/sygnatury aktu sięgamy do skanów. Nie
  przeglądamy skanów ksiąg ręcznie „na ślepo”. Użytkownik sam wpisuje zapytania w wyszukiwarkach, więc podawaj mu
  stronę i dokładne dane do wpisania.
- Historia poszukiwań: `historia_poszukiwan.txt` (w katalogu głównym, nie w `doc/`) to dziennik wyszukiwań (zapytania, wyniki, także puste,
  ślepe tropy, kandydaci, hipotezy, przejrzane sygnatury i skany). Na początku wątku poszukiwań przeczytaj go,
  żeby nie powtarzać tych samych wyszukiwań. Po każdej serii wyszukiwań lub przejrzanych skanów zaktualizuj go
  (zwykły tekst, myślniki, linie do 100 znaków). Hipotezy trzymaj tylko tam, nie w pliku GEDCOM.

## Zasady dotyczące `Untitled_1.ged`
- Wpisujemy **wyłącznie twarde dane oparte na dokumentach**. Żadnych niepotwierdzonych hipotez, domysłów ani
  „prawdopodobnych” powiązań.
- Każdy wpis powinien wskazywać dokument źródłowy (rekord `SOUR` / cytowanie z odwołaniem do pliku w `doc/`).
- Hipotezy i sugestie podawaj w rozmowie, nie w pliku GEDCOM.
- GED może zawierać dane z innych źródeł niż dokumenty w `doc/`. Zmieniaj istniejące dane tylko wtedy, gdy ewidentnie
  wynikają z dokumentu (np. data lub imię jednoznacznie odczytane); w razie niepewności zostaw GED bez zmian, a
  rozbieżność opisz w `historia_poszukiwan.txt`.
- Każdy materiał z `doc/` (akt, zdjęcie nagrobka, zrzut ekranu, inne źródło) musi mieć w GED komplet:
  1. rekord `SOUR` (`TITL` z opisem źródła, bez ścieżek plików) cytowany (`SOUR`) przy zdarzeniach z dokumentu,
  2. rekord `OBJE` (`FILE` = ścieżka względna `doc/<nazwa_pliku>`, `FORM`, `TITL`) podlinkowany z `SOUR` (`1 OBJE`),
  3. `NOTE` ze szczegółami odczytu (streszczenie pliku analizy `.txt`, niepewności oznaczone `[?]`) podlinkowaną
     przy zdarzeniu (`2 NOTE`), bez zmiany istniejących danych z innych źródeł.
  Przy każdym nowym dokumencie, a także przy przeglądzie, sprawdź, czego brakuje, i zaproponuj uzupełnienie.
  Dotyczy to też zdjęć nagrobków i innych typów źródeł (dla nagrobka: zdarzenie `BURI`/`DEAT`, `PLAC` cmentarza).
- Dane znalezione w indeksach (Geneteka, indeks PSNC/Poznań Project, FamilySearch, Find a Grave itp.) bez skanu
  warto dodawać do GED (osoby, rodziny, zdarzenia, np. rodzeństwo przodków), ale zawsze z adnotacją, że pochodzą
  z indeksu: `SOUR` (`TITL` opisuje indeks, np. „Indeks Geneteka: urodzenie, parafia X, akt nr Y”, bez `OBJE`)
  i `NOTE` z zaznaczeniem „dane z indeksu, bez skanu aktu [?]”. Obowiązuje zasada konsultacji GED poniżej.
  Hipotezy (np. domniemane pokrewieństwo bez dowodu w indeksie) nadal tylko w `historia_poszukiwan.txt`.
  Stałe pozwolenie użytkownika: wszystko, co wprost wynika z indeksów i nie jest hipotezą (rodzice, rodzeństwo,
  małżonkowie, daty, miejsca), dodawaj do GED od razu po wyszukaniu, bez osobnego pytania, a potem podaj
  jednolinijkowe podsumowanie i wiadomość commita. Nie dodawaj linii opartych na domyśle (np. zbieżność imion bez
  potwierdzenia), te zapisuj w historii z oznaczeniem [?].
- Przy niepewnym odczycie OCR (nazwiska, daty) nie pomijaj danych: wpisz formę z dokumentu jako podstawową, a
  wcześniejszy lub alternatywny wariant opisz w notatce z oznaczeniem niepewności (np. `[?]`), nie jako `aka`.
  Niczego nie usuwaj bez śladu.
- Zachowuj poprawność GEDCOM 5.5.1 (spójne linki FAMC/FAMS, unikalne ID, brak duplikatów osób).

## Daty i kalendarze
- W polu `DATE` w GEDCOM zawsze data w kalendarzu gregoriańskim (domyślny w GEDCOM), żeby sortowanie i wiek były
  spójne. Jeśli akt podaje datę juliańską (np. akty rosyjskojęzyczne po 1868 r.), przeliczamy ją (+12 dni w XIX w.),
  a oryginalny zapis z aktu opisujemy w notatce (np. „15/27 października 1884”).
- W plikach analizy w `doc/` zawsze podawaj obie daty (jak w akcie oraz gregoriańską), format `YYYY-MM-DD`,
  np. `1884-10-15 / 1884-10-27`. Gdy akt ma tylko datę gregoriańską, podaj jedną.

## Sposób pracy
- Jeden wątek naraz: w danym momencie jedno polecenie albo jedno pytanie. Gdy tematów jest więcej, pokaż je jako
  listę numerowaną, ale odpowiedzi oczekuj tylko na jeden z nich.
- Pytania zawsze numeruj.
- Numeracja ma być jednoznaczna: każda pozycja do omówienia (wątek, propozycja zmiany, niezgodność) dostaje
  własny, unikalny numer w całej odpowiedzi (1, 2, 3, ... ciągiem). Nie zaczynaj numeracji od nowa w kolejnych
  grupach i nie używaj powtarzających się numerów (np. kilku „1"), żebym mógł odnieść się do każdej pozycji
  osobno. Grupy możesz oznaczać nagłówkami bez numerów.
- Lista wątków jest dynamiczna: zakończone wątki usuwaj z listy, nowe dopisuj w trakcie pracy.
- Po zakończeniu każdego wątku (także w krótkich odpowiedziach, np. po commicie) zawsze wypisz ponownie
  pełną listę pozostałych punktów z ich numerami i krótkimi opisami, żebym nie musiał przewijać do góry.
- Listę wątków i pytania wypisuj zwykłym tekstem na ekranie. Nie używaj interaktywnych menu wyboru (formularzy);
  odpowiedź wpiszę sam.

## Git
- Zmiany w plikach innych niż `Untitled_1.ged` (np. `CLAUDE.md`, `historia_poszukiwan.txt`, pliki analizy w `doc/`)
  commituj i wypychaj (`git push`) samodzielnie, bez pytania, po każdej zakończonej zmianie.
- Zmiany w `Untitled_1.ged`: **przed edycją** skonsultuj się ze mną i opisz dokładnie, co zmienisz (które rekordy,
  jakie pola, z jakiego dokumentu). Po edycji pokaż podsumowanie zmian i **zawsze poproś o moje potwierdzenie**;
  dopiero po nim sam zacommituj i wypchnij (`git push`) ten plik. Bez potwierdzenia nie commituj.
  Wyjątek: gdy w czacie wprost potwierdzę (np. „tak", „wszystkie") listę zmian w GED, którą wcześniej
  opisałeś, po edycji możesz od razu zacommitować i wypchnąć bez ponownego pytania.
- Po każdej edycji `Untitled_1.ged` podaj w odpowiedzi gotową, krótką (jednolinijkową) wiadomość commita po
  polsku, opisującą zmianę (np. „Mateusz Trzybiński: zgon 1843 (akt zgonu Bardo), dodana córka Jadwiga”).
- Nie wprowadzaj zmian w `Untitled_1.ged` bez mojej akceptacji.
