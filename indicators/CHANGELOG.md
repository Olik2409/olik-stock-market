# Changelog: OLIK Session Map

Plik: `indicators/olik-session-map.pine` (Pine Script v6).

## v14.3

Poprawki po audycie v14.2 na żywym wykresie. Logika przebić, silnik sesji, położenie
i łączenie znaczników bez zmian.

- **Grafika nad świecami.** `indicator(...)` ma `behind_chart = false`: panel, etykiety
  i znaczniki nie są już przykrywane przez świece. Linie poziomów też leżą nad świecami.
- **Ramka panelu bez grubych boków.** Boczne komórki krawędzi usunięte (TradingView
  rysował je na kilkanaście pikseli). Przy odsunięciu 0 panel i pasek mają natywną
  ramkę tabeli 1 px. Przy odsunięciu większym od 0 zostaje cienka linia nad tytułem
  i pod ostatnim wierszem. `Brak` = bez ramki.
- **Podpisy pod torami wstążki nie są ucinane.** Autoskala TradingView obejmuje linie
  i boxy, ale nie etykiety, więc pod rzędem podpisów (albo pod prawymi podpisami
  najniższego toru) rysowana jest niewidoczna linia, która trzyma je w skali.
- **Przebite poziomy zostają do kolejnej sesji** (nowy input, domyślnie ON). Zdjęty
  albo wybity High/Low ostatniej zamkniętej sesji zostaje w kolumnie etykiet do
  otwarcia kolejnej sesji tego samego typu: przygaszony, kropkowany, z symbolem
  przebicia w kodzie (`AS H ▲`, `AS L ▼`, `EU H ✕`). Linia zaczyna się na świecy
  przebicia, czyli tam, gdzie kończy się ślad. Takie poziomy nie liczą się do
  `Nad ceną` / `Pod ceną` w panelu i nie mają alertów. Nie działa przy
  `Po przebiciu` = `Usun`.

Nowy input (na samym końcu listy, żeby zapisane ustawienia wcześniejszych pól się nie
przesunęły): `Przebite poziomy: zostaw do kolejnej sesji`.

## v14.2

Wstążka sesji w nowej formie (tory), znaczniki przebić przy poziomie, ramka panelu.
Silnik czasu, decyzje sweep / wybicie, etykiety poziomów i treść panelu bez zmian.

**Po aktualizacji sprawdź ustawienia w grupach Sesje i Panel** (tryb, pozycja,
odsunięcie, nowy input `Panel: ramka`). Kolejność inputów się zmieniła.

### Zmienione

- **Wstążka v3: tory sesji.** Każda pokazywana sesja ma własny cienki tor (od góry:
  AZJA, EU, USA, GPW), jak na wykresie Gantta. Odcinek to całe wystąpienie sesji;
  nakładanie EU-USA widać samo, bo oba tory są wtedy wypełnione. Fazy rozszerzone USA
  (noc, pre, post) leżą w torze USA, w jaśniejszych odcieniach koloru USA.
  - Sesja trwająca: pełny tor, wypełniona do znacznika "teraz", dalej kropkowany obrys
    do planowanego końca. Dzisiejsza zakończona: 55% wysokości toru. Poprzednie dni:
    35% wysokości toru. Kolor zostaje czysty, hierarchię buduje grubość.
  - Najbliższa sesja z otwarciem w ciągu 12 godzin: kreskowany obrys.
  - Szyny torów, pionowa kreska "teraz", podpisy pod torami (`EU 09:00–17:30`, przy
    lewej krawędzi okna, gdy start sesji jest poza ekranem) i po prawej (`EU 2h35m`,
    `USA za 35m`).
  - Blok torów schodzi pod napisy znaczników Low oraz pod linie i etykiety poziomów.
- **Znaczniki przebić stoją przy poziomie, na lewo od świecy przebicia.** Od świecy,
  która zrobiła High/Low, do świecy przebicia żadna świeca nie wyszła za poziom, więc
  napis leży w pasie wolnym od świec i późniejsze świece go nie przykrywają. Napis High
  jest nad poziomem, napis Low pod poziomem; kończy się o jedną świecę przed przebiciem
  (przy wybiciu po teście: przed świecą testu). Tekst, tooltip i ślad poziomu bez zmian.
  Gdy napis jest dłuższy niż wolny pas (sięga przed świecę High/Low sesji, zwykle na
  H1), odsuwa się w pionie za skrajną świecę spod napisu; ślad dalej pokazuje poziom.
- **Łączenie znaczników.** Znaczniki tej samej strony, których kotwice leżą bliżej niż
  szerokość napisu, a poziomy bliżej niż wysokość etykiety, dają jeden napis, np.
  `▲ AS H · EU H · US H`, na najwcześniejszej kotwicy.
- **Ramka panelu** jest zawsze widoczna, także z odsunięciem od krawędzi (zbudowana
  z komórek krawędzi). Zamiast siatki co drugi wiersz ma jaśniejsze tło. Tytuł
  pogrubiony. To samo w trybie `Pasek`.

### Dodane inputy

`Wstazka: grubosc toru (% osi cen)` (1,1), `Wstazka: szyny torow`,
`Wstazka: znacznik teraz`, `Wstazka: podpisy pod torami` (`Nazwa i godziny` / `Nazwa` /
`Brak`), `Wstazka: podpisy po prawej`, `Panel: ramka` (`Akcent` / `Szara` / `Brak`).

### Usunięte inputy

`Wstazka: grubosc (% osi cen)`, `Overlap EU-USA na wstazce`, `Kolor: nocna`,
`Kolor: pre-market`, `Kolor: post-market`.

### Przemianowane

`Overlap EU-USA: kolor` → `Kolor nakladania EU-USA (panel)`.

## v14.0

Wersja finalna. Silnik czasu, godziny sesji i High/Low sesji są bez zmian.

**Po aktualizacji kliknij Defaults w ustawieniach wskaźnika.** Kolejność inputów się
zmieniła, więc zapisane ustawienia mogą się przesunąć. Wartości domyślne odtwarzają
konfigurację roboczą: preset Standard, AZJA / EU / USA, sesje do 1h, linie "od zmiany
poziomu", filtr bliskości 1,0 x ADR, DO wyłączony, etykiety small. Prawy margines
wykresu: 25 barów.

### Zmienione

- **Etykiety poziomów nie łączą już różnych cen.** Każdy poziom ma własną etykietę
  w kolorze swojej linii. Etykiety leżące bliżej niż ich wysokość są rozsuwane wokół
  średniej ceny, a cienki łącznik prowadzi od końca linii do etykiety. Kolejność
  etykiet zawsze odpowiada kolejności cen. Wspólną etykietę (`EU L · AS L`) dostają
  tylko poziomy na tej samej cenie (różnica najwyżej ćwierć odstępu).
- **Tooltip etykiety poziomu sesji** podaje sesję i dzień jej startu, np.
  `pEU H  27 290,0 · EU pt 04.12`.
- **Sweep wymaga potwierdzenia.** Knot za poziom z zamknięciem z powrotem daje
  poziomowi status "testowany". Jeśli przez `Potwierdzenie sweepa (minuty)`
  (domyślnie 15) żadna świeca klasyfikacji nie zamknie się za poziomem, sweep jest
  potwierdzony i znacznik staje na świecy knota. Zamknięcie za poziomem w tym czasie
  to wybicie. Bez repaintu. Wartość 0 przywraca starą logikę.
- **Klasyfikacja przebić domyślnie na świecach 5m**: ten sam znacznik na M5, M15 i H1.
- **Znaczniki przebić** są etykietami z kodem poziomu: `✕ US L` (sweep), `▲ EU H`,
  `▼ US L` (wybicie). Tooltip podaje sesję, poziom, knot albo zamknięcie.
- **Ślad poziomu**: przygaszona linia od świecy, która zrobiła High/Low sesji, do
  świecy przebicia. Znacznik stoi zawsze na końcu linii poziomu, który zdjął.
- **Panel "OLIK Session Map"**: wąska, pionowa tabela (sesja, następne otwarcie, ADR,
  zasięg sesji, dzień, tydzień, poziom nad i pod ceną, ostatnie przebicie, bilans
  sesji). Poziomy pasek zostaje jako tryb `Pasek` (aplikacja mobilna).
- **Wstążka sesji v2**: pasek z nazwą sesji zamiast cienkiej linii, odcinki stykają
  się w obrębie sesji, nakładanie EU-USA w dwóch kolorach, starsze dni przygaszone,
  sesja trwająca z obrysem czasu pozostałego do końca.
- **Handel 23/5 na akcjach USA**: fazy `noc`, `pre`, `post` na wstążce od presetu
  Standard (przy sesji wykresu 24h albo rozszerzonej); komórka Sesja pokazuje fazę,
  przerwę 20:00-21:00 ET albo "rynek zamknięty"; WO, PWH/PWL, PMH/PML, MO i YO akcji
  są liczone z sesji regularnej.
- Domyślne: filtr bliskości 1,0 (było 1,5), DO wyłączony, odstęp etykiet 3,0.

### Zmiany w alertach

- `SWEEP` wychodzi dopiero w chwili potwierdzenia (domyślnie 15 minut po knocie),
  a nie na świecy knota. `BREAKOUT` wychodzi na zamknięciu świecy klasyfikacji (5m),
  która zamknęła się za poziomem. Treść alertów bez zmian.
- Alert `KEY HOUR` usunięty. Alerty open / close sesji bez zmian.

### Dodane inputy

`Potwierdzenie sweepa (minuty)`, `Znaczniki przebicia: ile ostatnich`,
`Znacznik: kod poziomu`, `Wstazka: grubosc (% osi cen)`, `Overlap EU-USA na wstazce`
(`dwa kolory` / `osobny kolor` / `brak`), `Panel: pozycja`, `Panel: ostatnie przebicie`.

### Usunięte inputy

- Cała grupa `Kluczowe godziny` (listy godzin, makro, napisy, pionowe linie),
  `Alerty na kluczowe godziny`, `Komorka: najblizsza kluczowa godzina`.
- `Znaczniki przebicia` (zastąpione przez `ile ostatnich`, 0 = wyłącz),
  `Wygas: ile ucietych linii trzymac`, opcje `Usun` / `Wygas` w `Po przebiciu`
  (teraz: `Slad + znacznik` / `Tylko znacznik` / `Usun`).
- `Overlap EU-USA: osobny kolor na wstazce` (zastąpione listą opcji).
- `Pelny panel: pozycja`, `Pelny panel: wersja kompaktowa`, tryb `Pelny panel`.

### Przemianowane

`Prog scalania etykiet` → `Odstep etykiet (% osi cen)`; `Wiersz 3: bilans sesji` →
`Bilans sesji` (domyślnie ON); `Pasek: odsuniecie od krawedzi wykresu` →
`Odsuniecie od krawedzi (% wysokosci)` (działa w panelu i w pasku);
`Baza poziomow dziennych` → `Baza poziomow referencyjnych (akcje)`;
`Pionowe linie open / close sesji` jest teraz w grupie `Sesje`.

## v13.1

Runda poprawek po audycie v13.0 na żywym wykresie. Silnik czasu i poziomy są bez
zmian; klasyfikacja przebić w trybie domyślnym daje te same wyniki co w v13.0.

### Zmienione

- **Próg scalania etykiet liczony z zakresu osi cen.** v13.0 liczyło próg z zakresu
  widocznych świec, zakładając, że linie i etykiety nie wpływają na skalę. Przy
  domyślnej autoskali TradingView wlicza je do skali, więc oś była szersza niż
  świece, a próg wychodził za mały (na US100 M5 17,7 pkt zamiast około 34) i etykiety
  się stykały. Teraz zakres do progu to widoczne świece, poziomy pozostałe po filtrze
  bliskości i rząd wstążki sesji. Input ma nową nazwę:
  `Prog scalania etykiet (% zakresu osi cen)`.
- **Wstążka sesji to odcinki pod świecami.** Zamiast znaczników przyklejonych do
  dolnej granicy obszaru cen (zasłaniały dołki świec) wstążka jest rysowana jako
  odcinki o grubości 4 w jednym rzędzie, 3% zakresu widocznych świec pod najniższym
  widocznym low. Każde wystąpienie sesji to jeden odcinek, nakładanie EU-USA jest
  osobnym odcinkiem w swoim kolorze. Rysowane są tylko odcinki z widocznego okna,
  najwyżej 60.
- **Kluczowe godziny** to małe trójkąty w rzędzie wstążki (jeden na świecę, godzina
  w tooltipie). Rząd napisów godzin (`Godzina przy znaczniku`) leży pod wstążką.
- Gdy w miejscu rzędu wstążki leży narysowany poziom, rząd schodzi tuż pod niego,
  żeby linia poziomu nie pokrywała się ze wstążką.
- **Pasek statusu v2: dwa wiersze, sześć kolumn, teksty do 16 znaków.**
  - Wiersz 1: `Sesja` (trwająca sesja i czas do jej końca, w nakładaniu do
    najbliższego końca; kolor i tło sesji; `poza sesja` albo `rynek zamkniety`),
    `Nastepne` (najbliższe otwarcie sesji, nigdy zamknięcie; powyżej 24 godzin dzień
    tygodnia i godzina), `Godzina` (najbliższa kluczowa godzina dnia; godzina makro
    w kolorze akcentu, mniej niż 15 minut przed nią tło w kolorze akcentu).
  - Wiersz 2: `ADR` (poniżej 50% szary, 50-90% biały, 90-120% bursztynowy, powyżej
    120% czerwony), `Zasieg sesji` (procent średniej z N sesji), `D` i `W` (zmiana
    względem otwarcia dnia i tygodnia), najbliższy poziom nad i pod ceną (kolor
    akcentu, gdy bliżej niż 0,10 ADR).
  - Zegar zniknął z paska (wraca opcją `Zegar w pasku`). Tooltip komórki sesji
    zawiera bilans sesji dnia, np. `AZJA -0,42% | EU +0,11% | USA -1,63%`.
- **`Zasieg linii poziomow`** ma teraz domyślnie wartość `od zmiany poziomu`.
- Input `Zmiana wzgledem Day open i Weekly open` nazywa się `Zmiana dnia i tygodnia (D, W)`.
- Limit linii wskaźnika podniesiony z 200 do 500 (wstążka to do 60 dodatkowych linii).

### Dodane

- **`Skala TradingView: tylko wykres ceny`** (domyślnie OFF). Włącz, jeśli w menu skali
  cen TradingView masz zaznaczone `Scale price chart only`: próg scalania jest wtedy
  liczony z samych świec.
- **`Sesje na akcjach: tylko gielda macierzysta`** (domyślnie ON). Na akcjach
  i funduszach widać tylko sesję giełdy instrumentu: `America/New_York` to USA,
  `Europe/Warsaw` to GPW (włącza się sama), inne strefy europejskie to EU,
  `Asia/Tokyo` to AZJA. Dla FX, CFD, crypto i kontraktów nic się nie zmienia.
- **`Klasyfikacja przebicia na zamknieciu`**: `swiecy wykresu` (domyślnie, jak dotąd),
  `5m`, `15m` albo `1h`. Przy stałym interwale klasyfikacja sweep / wybicie jest taka
  sama na każdym interwale wykresu. Bez repaintu.
- **Pasek statusu**: `Uklad paska` (`2 wiersze` / `1 wiersz`), przełączniki komórek
  (`Komorka: sesja...`, `nastepne otwarcie`, `kluczowa godzina`, `zasieg sesji`),
  `Wiersz 3: bilans sesji`, `Zegar w pasku`.
- **Aplikacja mobilna**: `Pasek: odsuniecie od krawedzi wykresu (% wysokosci)`
  (domyślnie 0). W aplikacji mobilnej TradingView nazwa instrumentu i legenda
  zasłaniają pasek przy górnej krawędzi. Wartość około 8-12 zsuwa pasek pod nie.
  Pine nie rozpoznaje telefonu, więc ustawienie działa tak samo na komputerze.

### Usunięte

- **Kalendarz makro**: grupa inputów `Kalendarz makro`, znaczniki i pionowe linie
  wydarzeń oraz komórka kalendarza w pasku. Rząd napisów pod wstążką zostaje tylko
  dla opcji `Godzina przy znaczniku`.
- Trzy znaczniki `plotshape` wstążki i kluczowych godzin (zastąpione odcinkami
  i etykietami). Jeśli miałeś zmienione ich style w zakładce Styl, te ustawienia
  przestają istnieć.

### Ustawienia TradingView

- Kolumna etykiet wymaga prawego marginesu co najmniej 25 barów (Ustawienia wykresu,
  Płótno, Marginesy, Prawy). Przy domyślnych 10 barach etykiety są obcinane przez oś cen.

### Migracja z v13.0

- Kolejność inputów się zmieniła (doszły nowe, kalendarz zniknął). Po wklejeniu nowego
  kodu sprawdź zapisane ustawienia wskaźnika, a najlepiej przywróć domyślne i ustaw
  je ponownie.
- Nazwy i formaty alertów są bez zmian.

## v13.0

Przebudowa z v12.0. Trzy cele w tej kolejności: czytelny wykres, godziny sesji
poprawne przez cały rok bez ręcznego przestawiania, kilka nowych funkcji.

### Dodane

- **Preset widoku** (`Minimal` / `Standard` / `Pelny` / `Wlasny`). Preset decyduje, ile
  warstw jest na wykresie; każdy element ma dodatkowo własny przełącznik.
  `Wlasny` oznacza, że decydują wyłącznie przełączniki.
- **Silnik czasu w strefach giełd.** Każda sesja ma własną strefę, godziny i dni
  robocze: Azja `0900-1530 Asia/Tokyo`, EU `0900-1730 Europe/Berlin`,
  USA `0930-1600 America/New_York`, GPW `0900-1705 Europe/Warsaw`. Zmiany czasu
  rozliczają się same.
- **`AZJA: zakres`**: `Kasowa Tokio` albo `Do otwarcia EU` (Azja kończy się dokładnie
  w chwili otwarcia sesji EU).
- **High/Low sesji z barów 5-minutowych**, identyczny na M5, M15, M30 i H1, także gdy
  sesja zaczyna się albo kończy w połowie świecy.
- **Kolumna poziomów** przy prawej krawędzi: krótkie kody (`AS H`, `EU L`, `US H`,
  `PDH`, `PDL`, `DO`, `WO`, `PWH`, `PMH`, `CC`...), etykieta zawsze za końcem swojej
  linii, cena w tooltipie etykiety.
- **Scalanie etykiet**: poziomy leżące bliżej niż próg dostają jedną etykietę
  (np. `PDH · US H`) na cenie wyższego. Etykiety nie są przesuwane, więc ich
  kolejność zawsze odpowiada kolejności cen, a dwie etykiety nigdy nie stoją bliżej
  siebie niż próg. Próg to 3,5% widocznego zakresu cen i rośnie z rozmiarem czcionki.
- **Jedna linia dla poziomów na tej samej cenie**: gdy dwa poziomy wypadają na
  (prawie) tej samej cenie, rysowana jest linia ważniejszego, a etykieta wymienia oba.
- **Rząd napisów czasu pod świecami**: godziny (opcja) i wydarzenia kalendarza stoją
  w jednym rzędzie tuż pod najniższą świecą. Napisy bliskie w czasie są łączone
  w jeden, a rząd omija poziomy, które wypadają w tym miejscu.
- **Filtr bliskości** `K x ADR` (default 1,5): dalsze poziomy nie są rysowane.
- **Limit linii i etykiet** dla presetów Minimal i Standard (default 10 i 8);
  przy nadmiarze odpadają najmniej ważne poziomy.
- **Wstążka sesji**: jeden cienki rząd znaczników na dole wykresu, z osobnym kolorem
  overlapu EU-USA. Style sesji: `Wstazka` / `Obrys` / `Box` / `Brak`.
- **Pasek statusu**: jeden wiersz (sesja, czas, najbliższe zdarzenie, ADR, DO, WO,
  najbliższy poziom nad i pod ceną, najbliższe wydarzenie kalendarza), szczegóły
  w tooltipach komórek. Nowe pozycje `top_center` i `bottom_center`.
- **Sweep kontra wybicie**: przebicie High/Low sesji jest klasyfikowane na zamknięciu
  świecy (bez repaintu). Krzyżyk = sweep, trójkąt = wybicie. Dwa teksty alertu:
  `OLIK | SWEEP ...` i `OLIK | BREAKOUT ...`.
- **`Po przebiciu`**: `Usun` (linia i etykieta znikają, zostaje znacznik) albo `Wygas`
  (ucięta, przygaszona linia bez etykiety).
- **`Trzymaj nieprzebite poziomy z X poprzednich sesji`** (default 1), liczone osobno
  dla każdego typu sesji. Starsze poziomy mają przedrostek `p` (np. `pEU H`).
- **Cash close USA (`CC`)**: zamknięcie ostatniej zakończonej sesji regularnej USA.
  Tryb `Auto` włącza poziom na indeksach USA i CFD na nie.
- **Kalendarz makro** wklejany w ustawieniach (`RRRR-MM-DD HHMM STREFA Nazwa; ...`):
  znaczniki także w przyszłości, najbliższe wydarzenie w pasku statusu, błędne wpisy
  pomijane z licznikiem w tooltipie.
- **USA: fazy rozszerzone** (nocna, pre-market, post-market) jako segmenty wstążki,
  tylko akcje i ETF-y USA, preset Pelny.
- **Baza poziomów dziennych** dla akcji i ETF: sesja regularna (RTH) albo sesja wykresu.
- **Statystyka sesji** w tooltipie paska: zasięg sesji jako procent średniej z 20 sesji
  danego typu oraz status High/Low poprzedniej sesji (nietknięty / zdjęty / wybity).
- **Alerty open i close dla każdej włączonej sesji** (wcześniej tylko EU open, USA open
  i USA close).

### Zmienione

- Kluczowe godziny: trzy listy, każda w swojej strefie (Europa `Europe/Warsaw`, USA
  `America/New_York`, Azja `Asia/Tokyo`). Godzina stoi na świecy, która ją zawiera
  (na H1 godzina 09:30 stoi na świecy 09:00). Znacznik to mały trójkąt w rzędzie
  wstążki sesji na dole wykresu (górną krawędź zajmuje pasek statusu), tylko dla
  ostatniego dnia; pionowa linia i napis z godziną są opcjonalne.
- Pionowe linie open i close sesji (dawny "auto-anchor") nie mają już napisów:
  open to linia kreskowana, close kropkowana, obie w kolorze sesji.
- Sesja, której planowany koniec już minął, jest pokazywana jako zamknięta, także
  gdy po jej ostatniej świecy nie ma jeszcze kolejnej (akcje po zamknięciu giełdy).
- Kolory: trzy kolory sesji, jedna szarość dla poziomów referencyjnych (PDH/PDL o ton
  jaśniejsze), jeden kolor akcentu. Horyzont poziomu rozróżnia styl linii: dzienne
  kropkowane, tygodniowe kreskowane, miesięczne i roczne ciągłe.
- Linie poziomów: domyślnie krótki odcinek za ostatnią świecą, do kolumny etykiet
  (nic nie leży na świecach). Opcje `od zmiany poziomu` i `caly wykres` zostały.
- Średni zasięg sesji liczony z 20 sesji danego typu (własny input), niezależnie od
  liczby sesji na wykresie.
- Opening Range liczony z czasu (`[start, start + długość)`), więc 30 minut na M15 to
  dokładnie 2 świece. Osobny limit boxów.
- Countdown w pasku używa tego samego filtra dni co rysowanie sesji.
- Alert kluczowej godziny nie wychodzi, gdy w tej samej minucie był alert open albo
  close sesji.
- Alert przebicia session High/Low wychodzi na zamknięciu świecy (wcześniej w chwili
  przebicia), bo dopiero wtedy wiadomo, czy to sweep, czy wybicie.
- Alert close sesji wychodzi na zamknięciu ostatniej świecy sesji.
- Nowa sesja jest rozpoznawana po dacie, a nie tylko po przerwie w świecach
  (na akcjach po ostatniej świecy sesji od razu następuje pierwsza świeca kolejnej).
- Pusty stan w pasku i panelu to `-`.
- Pełny panel (opcja) stoi domyślnie w lewym górnym rogu, żeby nie zasłaniał
  ostatnich świec ani kolumny etykiet.
- Cash close i poziomy sesji na akcjach: po zamknięciu giełdy liczy się właśnie
  zakończona sesja, a nie poprzednia.
- Zero ostrzeżeń kompilatora (było 42).

### Usunięte

- Ręczne przestawianie godzin przy zmianie czasu oraz przełącznik "pomiń weekend"
  (zastąpione strefami giełd i dniami sesji).
- Rozsuwanie etykiet w pionie (`f_deconflictGroup`, `f_deconflictSessions`).
- Limit "N sesji łącznie" (`keepN`): każdy typ sesji ma własne limity.
- Moduł "Okno makro" (tło i etykieta `US DATA`).
- Tło (`bgcolor`) overlapu EU-USA: overlap jest teraz kolorem na wstążce.
- Osobne kolory i style każdego poziomu referencyjnego oraz ustawienia pozycji
  etykiet High/Low.

### Nazwy alertów

Format bez zmian względem v12: `OLIK | EU OPEN 0900-1730 WAW | EURUSD`,
`OLIK | USA OPEN 1530-2200 WAW | NAS100`, `OLIK | USA CLOSE 1530-2200 WAW | NAS100`,
`OLIK | KEY HOUR 15:30 WAW | NAS100`, `OLIK | SWEEP EU HIGH 1.0845 | EURUSD`.
Okno sesji jest podawane w strefie wyświetlania. Nowe: `AZJA OPEN/CLOSE`, `EU CLOSE`,
`GPW OPEN/CLOSE`, `BREAKOUT ... HIGH/LOW`.

### Ograniczenia

- Kolumna etykiet stoi za ostatnią świecą, więc wykres potrzebuje wolnego miejsca po
  prawej stronie (prawy margines).
- Próg scalania etykiet jest liczony dla automatycznej skali cen. Po ręcznym
  ściśnięciu skali albo na bardzo niskim panelu trzeba zwiększyć
  `Prog scalania etykiet`.
- Wskaźnik czyta widoczny zakres wykresu, więc TradingView przelicza go przy
  przewijaniu i zmianie powiększenia.
- Linie `od zmiany poziomu` i `caly wykres`, obrysy sesji oraz pionowe linie
  przechodzą przez świece z natury rzeczy; domyślny widok ich nie używa.
- Fazy rozszerzone USA są liczone z własnych okien czasu w strefie Nowego Jorku
  i pojawiają się tylko wtedy, gdy wykres ma włączone notowania poza sesją regularną.

### Migracja z v12

1. Wklej nowy kod do edytora Pine i dodaj wskaźnik do wykresu. Lista ustawień jest
   inna niż w v12, więc w oknie ustawień wybierz `Przywróć domyślne`.
2. Godziny sesji są teraz w czasie giełdy, a nie w czasie warszawskim. Jeśli w v12
   miałeś własne godziny, wpisz je w strefie giełdy i nie przestawiaj ich przy
   zmianie czasu.
3. Wybierz preset widoku (na start `Standard`). Na GPW włącz sesję `GPW`, na akcjach
   wybierz bazę poziomów dziennych.
4. Zostaw po prawej stronie wykresu margines około 15-20 świec na kolumnę etykiet.
5. Utwórz alert `Dowolne wywołanie funkcji alert()` na nowej wersji. Teksty alertów
   mają ten sam format, ale alert przebicia High/Low i alert close sesji przychodzą
   na zamknięciu świecy.
