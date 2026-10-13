# Literaki

🛠️ **[Jak to robimy](How-we-build)** — jak powstaje ta aplikacja, z pomocą agentów AI *(strona po angielsku)*

> [!WARNING]
> **Projekt w budowie.** Literaki dopiero powstają: coś może nie działać, a wygląd
> jeszcze się zmieni. Przepraszamy — i dziękujemy za cierpliwość.

Krzyżówkowa gra w słowa, w której premię niesie **kolor pola, a nie litera** — i liczy się to, czy
kolor płytki **pasuje** do koloru pola. Dwóch do czterech graczy, zegar szachowy, cztery języki gry.
**Bez zakładania konta.**

### ▶ [Zagraj](https://literakilounge.com)

![Strona główna](images/home-pl.png)

## Jak zacząć

1. Wejdź na **[literakilounge.com](https://literakilounge.com)** i kliknij **Nowy stolik** (na telefonie: w zakładce **Stoliki**).
2. Ustaw stolik. Każda opcja opisuje się na ekranie sama, a formularz otwiera się tam, gdzie
   zostawił go poprzedni stolik.

   - **Język** — to, w co gra *ten serwer*; klient pyta o to serwer, zamiast decydować sam:
     dziś polski, english, español i українська. Pod listą jest wypisany **słownik** tego języka —
     to nie jest osobny wybór, bo każdy język ma jeden.
   - **Nazwa stolika** — *Opcjonalnie — pokaże się na listach i w czasie gry.* Licznik obok pola
     pokazuje, ile znaków z 32 już zajęła.
   - **Liczba miejsc** — dwa, trzy albo cztery.
   - **Zegar** — *Szybka*, *Godzinna*, *24h*, *Trzydniowa*, *Tygodniowa*, *Bez zegara*
     albo *Własna*, w tej kolejności, a przy każdej wypisany jest jej budżet. Pod listą jedno zdanie
     mówi, co znaczy wybrany, na przykład *1 h na całą partię dla każdego gracza.*
     *Trzydniowa* i *Tygodniowa* dają każdemu graczowi 3 albo 7 dni na całą partię, ale jeden ruch też
     ma swój limit czasu: kto nie zdąży, przegrywa na czas, dokładnie tak, jak gdy
     skończy mu się budżet. W Twojej turze zegar odlicza do tej granicy, jeśli wypada ona
     przed końcem całego budżetu.
     *Własna* to pełne minuty, od jednej minuty do dwudziestu czterech godzin.
   - **Sprawdzanie słów** — *Autowalidacja* albo *Kwestionowanie słów*. Co każde z nich robi partii,
     jest na [stronie zasad](Zasady#checking).
   - **Twoje imię** — a jeśli jesteś zalogowany, tego pola nie ma: grasz pod swoim loginem.

3. **Kto może dołączyć.** *Tylko z zaproszeniem*: stolika nie ma na żadnej liście, wysyłasz link
   albo sześcioznakowy kod i sam zaczynasz partię. *Otwarty dla wszystkich*: stolik trafia na
   stronę główną, a partia rusza sama, gdy zbierze się komplet.
4. **Kto może oglądać** — to inne pytanie niż poprzednie i dotyczy *partii*, a nie pokoju.
   *Każdy może oglądać*: po rozpoczęciu partia jest na stronie głównej i każdy może ją otworzyć.
   *Tylko gracze przy stole* robi z niej **partię ukrytą** — nie ma jej na żadnej liście, serwer nie
   wpuści nikogo bez miejsca przy stole, a strona główna pokazuje tylko, **ile** takich partii trwa.
   Poczekalnia powtarza to przed pierwszą płytką: *Tej partii nikt z zewnątrz nie będzie mógł
   oglądać.*
5. **Utwórz stolik** — trafiasz prosto do poczekalni, z linkiem, kodem i przyciskiem
   **Kopiuj link**.

**Którym sposobem zaprosić.** Jeśli wiesz, że ta osoba ma tu konto, **zaproś ją po imieniu** — w
poczekalni zalogowany gospodarz ma pole **Zaproś gracza**: wpisujesz nazwę, wybierasz z listy,
zapraszasz, i nie trzeba do tego niczego poza aplikacją. Jeśli tego nie wiesz, lepszy jest wciąż
**link** albo **sześcioznakowy kod**, bo nazwa, która nikogo tu nie oznacza, do nikogo nie dotrze.
Tak czy tak miejsce nie jest trzymane: zaproszenie widać u niej na stronie głównej, w
**Zaproszeniach**, a **wchodzi dopiero wtedy, gdy sama przyjmie**.

![Zakładanie stolika](images/create-pl.png)

**Konta nie musisz zakładać**; z kontem wracasz do swoich partii na innym urządzeniu.

Na stronie głównej widać partie w toku — można je **oglądać**, nie siadając — oraz stoliki, które
czekają na graczy — obie listy są zwinięte i rozwijasz je nagłówkiem, przy którym stoi liczba.

W prawym górnym rogu strony głównej jest **zębatka**, ta sama co na ekranie planszy, i za nią stoi
wszystko, co dotyczy tej przeglądarki: **język interfejsu**, **wygląd planszy**, przełącznik
**Powiadomienia** — przeglądarka odezwie się, gdy przyjdzie Twoja kolej, ktoś usiądzie, ktoś
zaprosi Cię do gry, partia ruszy albo opadnie chorągiewka — oraz **Konto**: logowanie, zakładanie
konta, przypomnienie hasła i Twoje zdjęcie.

📖 **[Zasady gry](Zasady)** — kolory, mnożniki, bingo, wymiana i koniec partii.

## Ekran gry

![Stolik w trakcie gry](images/game-pl.png)

Trzy części: **wiersz nad planszą**, **plansza ze stojakiem i przyciskami pod nią** oraz **kolumna
obok planszy**. Na telefonie drugiej kolumny nie ma.

### Wiersz nad planszą

**Jedzie z Tobą w dół strony**, i tylko na tym ekranie: strona jest wyższa niż okno telefonu, więc
wiersz przyklejony do góry znikałby dokładnie wtedy, gdy dojedziesz do stojaka.

- **domek** (*Strona główna*) — wyjście, które nic nie kosztuje: stolik zostaje i znajdziesz go na stronie
  głównej.
- **‹** i **›** — *Poprzednia partia* i *Następna partia*: jeden krok do innej Twojej partii, bez
  wracania na stronę główną. Rysują się tylko wtedy, gdy jest dokąd przejść; przy koncie są to
  partie, które serwer wciąż wypisuje jako Twoje, więc partia zostawiona na innym urządzeniu też
  jest w tym kręgu.
- **zębatka** (*Ustawienia*) — ta sama co na stronie głównej.
- **znak zakładki**, na drugim końcu wiersza — o nim niżej.

### Zakładki: kilka pomysłów na jeden ruch

Na planszy mieści się jeden układ naraz, więc żeby obejrzeć drugi pomysł, trzeba rozebrać pierwszy.
**Zakładka jest po to, żeby go nie tracić**: układasz ruch, zapamiętujesz go jednym naciśnięciem i
układasz następny — a potem wracasz do tego, który wyszedł lepiej, i dopiero wtedy zatwierdzasz.

Naciśnięcie znaku sprawia, że **ruch zostaje zapamiętany, ale nie zagrany**. Twoja kolejka jest
nietknięta, stolik nic o tym nie wie, a do pozostałych graczy nie idzie nic. Znak jest **pustą
wstążką**, dopóki ruch, który masz przed sobą, nie jest jednym z zapamiętanych, i **pełną,
granatową**, gdy jest — tym samym granatem, którym analiza zaznacza *to jest ten, który wybrałeś*.
Znak nosi podpis *Zapamiętaj ten ruch*.

- Ruchy stoją obok planszy pod nagłówkiem **Zakładki tej tury**, z liczbą zapamiętanych; nagłówek
  jest też sposobem, żeby je złożyć.
- Każdy wiersz niesie **najdłuższe słowo, jakie ruch układa**, **pole, na którym to słowo się
  zaczyna**, i **ile dałby punktów** — liczone na planszy takiej, jaka jest teraz, a nie liczba,
  którą pokazywał przycisk w chwili naciśnięcia.
- Wiersze stoją **od najlepszego**, a nie w kolejności zapamiętywania.
- **Naciśnij wiersz, a ten ruch wraca na planszę.** Gdy nie może, wiersz mówi o tym, zanim
  naciśniesz: *Pola tego ruchu nie są już wolne.* albo *Nie masz już na stojaku płytek tego ruchu.*
- **Dziesięć na turę** to sufit: *Dziesięć zakładek na turę to maksimum.*
- Lista **znika razem z turą**, dokładnie tak jak płytki, które ułożyłeś. Same zakładki zostają przy
  partii — w tej przeglądarce i na serwerze, żeby znalazło je inne urządzenie.
- 🔴 **Zakładka jest tylko Twoja.** To ruch na własnym stojaku, więc powiedziałaby, co trzymasz;
  nikt inny przy stole jej nie przeczyta.

**A po partii jest z nich jeszcze jeden pożytek.** W **Analizie partii** każda Twoja tura otwiera
się na najlepsze ruchy, jakie silnik znalazł w tej pozycji — po *Punktach* albo po *Strategii*, jak
sobie zażyczysz. Ruch, który zapamiętałeś, jest na tej liście oznaczony: **Twoja zakładka**.

![Zakładka wśród dziesięciu](images/review-pl.png)

A zakładka, której na liście nie ma, nie znika po cichu. Pod dziesiątką stoi **Zakładki, których nie
ma wśród dziesięciu**, i każda mówi, co się stało — bo to nie są cztery sposoby powiedzenia
jednego:

- *Gorsza niż wszystkie dziesięć.*
- *Przeszukanie nie doszło tak daleko — nie ma jej wśród znalezionych.* Przeszukanie dostaje budżet,
  a zatłoczona plansza potrafi go przeżyć; to, co wróciło, jest wtedy najlepsze ze znalezionych, a
  nie najlepsze, jakie było.
- *Nie jest słowem w słowniku przeglądu.*
- *Ta tura nigdy nie została rozegrana.*

### Przyciski pod planszą

Na wąskim ekranie **sześć z siedmiu przycisków to same znaki, bez podpisów** — słowa pojawiają się
obok znaków dopiero na szerokim oknie. Wyjątkiem jest zielony **Zatwierdź**, który podpis nosi
zawsze. Dlatego ten spis jest tutaj.

![Przyciski pod planszą](images/actions-pl.png)

W tej kolejności, od lewej:

| | co robi |
|---|---|
| **Zatwierdź** | zagrywa ułożone słowo. ⚠️ **Napis nie zawsze jest tym czasownikiem**: gdy układ nie jest poprawnym ruchem, przycisk pisze *Ruch nieprawidłowy*, a gdy któregoś ze słów nie ma w słowniku — *Nie ma takiego słowa:* i wypisuje które. Gdy wszystko gra, pokazuje liczbę punktów. |
| **⚑ Zakwestionuj** | kwestionuje słowo poprzednika. Jako jedyny ma obwódkę zamiast wypełnienia, i działa tylko przy [kwestionowaniu słów](Zasady#checking) |
| **⇄ Wymień** | wymienia płytki. Te do oddania wskazujesz **na stojaku**, a nie kładąc je na planszy. W trakcie wysyłania przycisk pokazuje **…** |
| **⚐ Zrezygnuj** | poddajesz tę partię. Kto się poddał, nie wygrywa, nawet prowadząc — [zasady](Zasady) |
| **⇥ Pas** | oddajesz kolejkę, nic nie zagrywając |
| **↺ Cofnij** | zdejmuje z planszy **cały ułożony układ naraz** — patrz niżej |
| **⚄ Tasuj** | przestawia płytki na stojaku w losowej kolejności. **To nie jest ruch** — nie kosztuje kolejki i działa także wtedy, gdy nie jest Twoja kolej |

> [!NOTE]
> **Pięć z nich pyta, zanim cokolwiek wyśle** — Zatwierdź, Zakwestionuj, Wymień, Zrezygnuj i Pas.
> **Cofnij, Przywróć i Tasuj nie pytają o nic**, bo niczego nie wysyłają: zmieniają tylko to, co masz
> przed sobą, i zawsze możesz to odkręcić.

#### Zdejmowanie liter z planszy: Cofnij i Przywróć

Płytkę odłożoną na planszę — dopóki nie zatwierdzisz ruchu — możesz zdjąć na trzy sposoby:

- **dotknij jej** (albo kliknij) — wraca na stojak. ⚠️ Jeden wyjątek: dotknięcie **blanku** pyta o
  literę jeszcze raz, zamiast go zdejmować, bo zmiana zadeklarowanej litery jest częstsza niż
  rezygnacja z niej. Blank zdejmiesz, przeciągając go na stojak;
- **przeciągnij ją** z powrotem na stojak — albo na inne pole, jeśli chcesz ją tylko przesunąć;
- **naciśnij ↺ Cofnij** — i to zdejmuje **wszystko naraz**, cały ułożony układ.

**Po cofnięciu ten sam przycisk zamienia się w ↻ Przywróć** i jednym naciśnięciem kładzie z powrotem
dokładnie to, co przed chwilą zdjął:

![Przycisk po cofnięciu](images/restore-pl.png)

Oferta przywrócenia znika, gdy **położysz kolejną płytkę** albo gdy **ktokolwiek przy stole wykona
ruch** — bo wtedy plansza nie jest już ta sama, na którą te płytki były kładzione.

⚠️ **Nic z tego nie dotyczy płytek już zagranych.** Cofnąć można wyłącznie własny, jeszcze
niezatwierdzony układ; zatwierdzonego ruchu nie cofa nikt.

### Klawiatura

Pod przyciskami stoi wiersz z nazwami klawiszy, i widzi go każdy, kto ma miejsce przy stole:
**↑↓←→** *przesuwa kursor*, **A–Ż** *kładzie płytkę*, **Shift + litera** *kładzie blank*, **Spacja**
*obraca kierunek* — wiersz mówi, w którą stronę idzie teraz, *poziomo →* albo *pionowo ↓* —
**Enter** *zatwierdza ruch*, **Backspace** *cofa ostatnią płytkę*, **Esc** *cofa cały ruch*.
Cały ruch da się zrobić bez wskaźnika.

### Kolumna obok planszy

- **Zakładki tej tury** — tylko wtedy, gdy jakieś są, i nad wszystkim innym.
- **Gracze** — wszyscy przy stole: imię, **Ty** przy Twoim, punkty i pozostały czas, gdy stolik ma
  zegar. Znaczek pokazuje, czyja jest kolej, a pod listą stoi **Ostatni ruch**: czyj był, jakie
  słowa ułożył i ile dał. Zdjęcia, jeśli są, też są tutaj.
- **Podgląd ruchu** — gdy na planszy leżą płytki: każde słowo, jakie ruch układa, litera po literze,
  z premiami i sumą. Zanim cokolwiek położysz: *Połóż płytki na planszy, żeby zobaczyć punktację.*
- **Pozostało** otwiera płytki, których nikt jeszcze nie widział — *Pełna pula bez tego, co na
  planszy i na Twoim stojaku.* Pod nim **Przebieg partii** i **Zobowiązanie do tego rozdania**,
  które otwiera skrót opublikowany przez serwer, zanim rozdał choć jedną płytkę — 🎲 **[Jak losujemy
  płytki](Losowanie)**. **W worku:** — ile zostało do dobrania — i **Język** stolika stoją pod
  planszą.
- **Czat** — wiadomości przy tym stole.

## Boty

Nie masz kompletu graczy? **Gospodarz stolika może posadzić na wolnym miejscu bota** — przycisk
**Dodaj bota** jest w poczekalni i widzi go tylko gospodarz.

- **Bot gra tylko przy autowalidacji.** Nie kwestionuje słów i nie da się go posadzić przy stoliku
  z kwestionowaniem.
- **Stolik może być z samych botów.** Gospodarz może posadzić bota na każdym miejscu i tylko oglądać partię.
- **Przy słowniku STANDARD albo BROAD boty znają tylko popularne słowa.** Janko, Gniewko i Jagienka grają słowami z [POP0](https://github.com/robmar-net/literaki-slownik/wiki/Slownik-POP0), Bà Triệu, Brynhildr, Thalia i Grażyna słowami z [POP](https://github.com/robmar-net/literaki-slownik/wiki/Slownik-POP); Żubr zna cały słownik stołu. Każde słowo nadal sprawdza słownik stołu. Przy SJP nic się nie zmienia.
- **Bot gra w tę samą grę co Ty** — tym samym łączem, na tych samych zasadach i z tym samym
  zegarem. Nie widzi niczego, czego nie widzi gracz.
- **Jeśli bot zamilknie, przepada jego kolejka, a nie miejsce.** Gdy nie zagra przez minutę, serwer
  pasuje za niego; bot zostaje w grze i zachowuje punkty.

### Osiem poziomów

Od najsłabszego. Liczby są z partii przeciw Brynhildr przy polskim stoliku, bo wynik bez podanego
przeciwnika nic nie znaczy. Są dwie kolumny: dla słownika SJP i dla STANDARD lub BROAD, gdzie boty
znają mniej słów (także Brynhildr). **Aplikacja pokazuje przy nazwie bota liczbę dla słownika
stołu**; przy Bà Triệu i Żubr ma zamiast liczby krótki opis:

| | poziom | z Brynhildr, słownik SJP | z Brynhildr, STANDARD lub BROAD |
|---|---|---|---|
| <img src="images/bot-janko.png" width="48" alt=""> | **Janko** | ≈ 100 | ≈ 90 |
| <img src="images/bot-gniewko.png" width="48" alt=""> | **Gniewko** | ≈ 140 | ≈ 130 |
| <img src="images/bot-novice.png" width="48" alt=""> | **Jagienka** | ≈ 250 | ≈ 180 |
| <img src="images/bot-weird.png" width="48" alt=""> | **Bà Triệu** | ≈ 320 | nie mierzono |
| <img src="images/bot-calm.png" width="48" alt=""> | **Brynhildr** | ≈ 360 | ≈ 330 |
| <img src="images/bot-thalia.png" width="48" alt=""> | **Thalia** | ≈ 440 | ≈ 400 |
| <img src="images/bot-strong.png" width="48" alt=""> | **Grażyna** | ≈ 440 | ≈ 410 |
| <img src="images/bot-zubr.png" width="48" alt=""> | **Żubr** | ≈ 440 | nie mierzono |

**Żubr to ósmy poziom i można ją wybrać.** Jest najmocniejsza i wciąż rozwijana; nad ruchem myśli
sekundy. Punktów zdobywa tyle co Grażyna, a mimo to jest silniejsza, bo **przeciwnik zdobywa przy
niej mniej** — Brynhildr około 14 punktów na partię mniej. Dlatego Żubr częściej wygrywa: około
92 % partii z Brynhildr, Grażyna 89 %. Pozostałe boty wybierają ruch po punktach i co najwyżej
szybkim spojrzeniu naprzód; Żubr rozgrywa najlepsze ruchy na wielu odgadniętych stojakach
przeciwnika, a w końcówce liczy partię do ostatniego ruchu. Przy słowniku STANDARD albo BROAD
tylko Żubr zna cały słownik stołu; pozostałe boty znają tam same popularne słowa. Więcej —
[How the bots play](Bots) *(po angielsku)*.

> [!WARNING]
> **Te liczby zmieniają się z dnia na dzień** — w grze zmienia się dużo i tabela wyżej może już być
> nieaktualna. **Aktualną liczbę sześć botów ma przy swojej nazwie w poczekalni**, i to jest źródło.
> Bà Triệu i Żubr mają tam zamiast niej krótką notkę, więc dla nich jedyną liczbą jest tabela wyżej.

Ta sama Brynhildr przeciw Jankowi zdobywa **500**, a przeciw Grażynie **330**: ten sam bot, sto
siedemdziesiąt punktów różnicy. **Poziom nie ma jednej średniej** — silniejszy przeciwnik zabiera
planszę i płytki.

Cztery rzeczy, których tabela nie powie:

- **Janko i Gniewko są do nauki, a partia z nimi trwa wyraźnie dłużej.** Kładą mniej płytek na
  turę, więc worek pustoszeje wolniej i ruchów jest sporo więcej. To jedyna zmiana, którą czuć od
  razu.
- **Słabszy bot nie zawsze gorzej widzi.** Janko i Gniewko widzą wszystkie ruchy, które widzi
  Grażyna, i odmawiają tych wysoko punktowanych; Jagienka i Brynhildr naprawdę przegapiają ruchy.
  Jedno i drugie daje słabszego przeciwnika, ale przy planszy czuć to zupełnie inaczej.
- **Thalia i Grażyna mają tę samą liczbę i to nie pomyłka.** Grażyna jest odrobinę silniejsza, ale
  różnica, która naprawdę je dzieli, to zamiar: Thalia **celowo** zostawia otwarte pola premii
  słownej — mniej więcej trzy razy częściej niż Grażyna — i płaci za to kilka punktów na partię.
  W aplikacji ma to dopisane przy nazwie.
- **Bà Triệu to nie poziom, tylko mieszanka.** Przed każdym ruchem losuje jeden z sześciu pozostałych
  silników i gra jak on, więc dwie partie z nią są do siebie mniej podobne niż dwie partie z
  kimkolwiek innym, a w aplikacji zamiast liczby ma *Zobacz i oceń samodzielnie*. Widać to też z
  drugiej strony: Brynhildr zdobywa przeciw niej prawie 20 punktów więcej niż przeciw drugiej
  Brynhildr, bo mieszanka zostawia na planszy więcej niż jeden równy gracz o tej samej średniej.

> [!NOTE]
> To boty przeciw botom: **nikt nie zmierzył bota przeciw człowiekowi**, a wynik gracza leży gdzieś
> między tymi wierszami. Każda strona języka podaje liczby ze stolików w swoim języku — te są
> z polskich.

### Czat z botami (test)

*Eksperymentalny czat z botami AI, bez związku z silnikiem gry ani wynikiem partii.* Domyślnie jest
wyłączony:

- **Najpierw trzeba się zapisać**, w **Ustawieniach**.
  Dopiero wtedy przy zakładaniu stolika pojawia się *Rozmowa z botami*. *Rozmowa z botami (AI) jest
  dostępna dla zalogowanego gospodarza.*
- **To, czy boty przy stoliku rozmawiają, widać, zanim usiądziesz**, i w poczekalni, a gospodarz może
  wyłączyć rozmowę w trakcie gry.
- **Sama gra się nie zmienia.** *Zawsze grają przy użyciu zwykłego silnika gry, bez udziału AI; AI
  służy tylko do rozmowy.*
- *Boty to modele językowe, nie rozumne osoby. Mogą się mylić, zmyślać i źle rozumieć sytuację.*
  *Czat jest tylko dla osób pełnoletnich. Wszyscy przy stole muszą wiedzieć, że rozmawiają z
  botami, i zgodzić się na ten tryb.*
- **Jeśli bot wspomni o pogodzie, to o warszawskiej, nigdy o Twojej.** Serwer pobiera prognozę dla
  stałych współrzędnych Warszawy z MET Norway; nigdy nie pyta, nie zgaduje ani nie zapisuje, gdzie
  jest gracz. Prognoza starsza niż dwie godziny w ogóle nie trafia do botów. *Dane pogodowe: MET
  Norway* — źródła są na [stronie licencji](Licenses#weather).
- **Bot pamięta wasze wcześniejsze partie.** Dla każdego zalogowanego gracza przy stoliku bot
  dostaje zapis waszych zakończonych partii z tą samą postacią bota, pod jakimkolwiek imieniem wtedy
  siedziała: ile ich było i od kiedy, ostatnią wspólną partię (datę, wyniki i z kim jeszcze
  graliście), bilans partii jeden na jeden, rekordy i bieżącą serię. Partie ukryte i te, które
  usunąłeś ze swojej listy, są pomijane.

Co czat wysyła dostawcy modelu, opisuje [Twoje dane](#twoje-dane).

## Języki

| | |
|---|---|
| **Interfejs** — 11 | polski · english · українська · français · deutsch · español · italiano · tiếng việt · 日本語 · 한국어 · 简体中文 |
| **Gra** — litery i słownik — 4 | polski (SJP) · english (ENABLE1) · español (RLA) · українська (spell-uk) |

Język interfejsu wybierasz dla siebie i pamięta go przeglądarka. Język gry ustala się przy
zakładaniu stolika i obowiązuje wszystkich, którzy przy nim siedzą — to on decyduje o literach, ich
wartościach i słowniku.

## Skąd się biorą płytki

Rozdanie jest przesądzone, **zanim padnie pierwsza płytka**, i serwer ogłasza to, zanim zobaczy
jakikolwiek ruch. Po partii przeglądarka sama sprawdza, że się zgadza.

🎲 **[Jak losujemy płytki](Losowanie)** — wzór, algorytmy i jak sprawdzić partię samemu.

## Twoje zdjęcie

Zdjęcie należy do **konta**; gość go nie ma. Jest za **zębatką** w prawym górnym rogu, na ekranie
**Konto**.

**Dodaj zdjęcie** otwiera Twoje obrazki. Na wybranym pojawia się koło, wpisane centralnie, a Ty
przesuwasz je i zmniejszasz — palcem, myszą albo strzałkami i suwakiem **Rozmiar**. Następny krok
pokazuje wycięte koło w rozmiarze, w jakim naprawdę będzie widoczne, i nic nie idzie na serwer,
zanim tego nie zatwierdzisz. **Zmień zdjęcie** i **Usuń zdjęcie** są w tym samym miejscu, kiedy
tylko zechcesz.

![Wycinanie zdjęcia](images/photo-pl.png)

🔴 **Widzą je wszyscy przy stoliku** — ci, z którymi grasz, ci, którzy oglądają, i ci, którzy nie
mają żadnego konta. Aplikacja mówi to samo przy przycisku: *Zdjęcie widzą inni gracze przy stoliku i
na Twojej karcie.* Warto to przeczytać, zanim wgrasz twarz.

Gdzie się pojawia:

- na **stronie startowej**, w rogu obok Twojego loginu;
- na **Twojej karcie gracza**, gdzie zastępuje kafelek z literą;
- na **pasku miejsc** obok planszy — na szerokim ekranie u każdego, kto je ma; na telefonie tylko u
  gracza, który ma ruch, a przy czterech miejscach nawet u niego nie, bo w kafelku nie mieści się
  naraz twarz i czytelne imię;
- w **poczekalni** i na **ekranie końca partii**.

![Zdjęcie na pasku miejsc](images/seats-pl.png)

Dwie rzeczy o samym pliku:

- **Koło to sposób rysowania, a nie sposób przechowywania.** Z przeglądarki wychodzi kwadrat, w
  którym siedzi to koło, razem z rogami, a zaokrąglają go dopiero ekrany. Zdjęcie ma też własny
  adres, a ten adres ma każdy, kto zobaczył Twoją twarz.
- Leży **na serwerze**, przy koncie — nie w tej przeglądarce. To odwrotnie niż zapisane partie, o
  których aplikacja mówi *trzymane na tym urządzeniu*. Jest zapisane jako obrazek 256 × 256 i
  żadnego innego rozmiaru serwer nie przyjmuje.

## Twoje dane

Grać można bez konta, a bez konta nic tutaj nie przeżywa stolika. Co jest tak czy inaczej:

- **imię, które podasz**, i identyfikator gracza — trzymane w Twojej przeglądarce (`localStorage`);
  imię trafia też na serwer, kiedy siadasz, i zostaje przy Twoim wpisie gracza;
- **stan stolika i czat** — na serwerze; stan **ginie razem ze stolikiem**, a czat jest usuwany
  **7 dni** po zakończeniu partii;
- **u dostawcy modeli językowych — tylko przy stoliku, przy którym gospodarz włączył rozmowę z
  botami:** wiadomości czatu tego stolika oraz stan partii potrzebny do rozmowy są wysyłane do
  usługi OpenRouter i do dostawców modeli, do których ona kieruje zapytania, wyłącznie w trybie bez
  zatrzymywania danych (zero data retention). Dla każdego gracza przy tym stoliku, który jest
  zalogowany na konto, wysyłany jest też zapis jego wcześniejszych zakończonych partii z tą samą
  postacią bota: daty, wyniki, rozstrzygnięcia oraz imiona pozostałych graczy w tych partiach;
  partie, które gracz usunął ze swojej listy, są pomijane. Nie są wysyłane Twój adres e-mail, hasło,
  identyfikator ani adres IP;
- **prawo powrotu** do stolika wygasa po **48 godzinach**, porzucone stoliki są sprzątane po **72**
  (powiadomienie przychodzi 12, 4 i 1 godzinę wcześniej);
- **logi serwera** — nie są nigdzie wysyłane; hosting (fly.io) trzyma je przeszukiwalnie przez
  **7 dni** i żadnej dłuższej retencji nie deklaruje.

**Konto dokłada do tego, na serwerze:**

- **Twój adres, i nigdy jako adres.** Trzymany jest w postaci zwiniętej — HMAC-SHA-256 pod kluczem,
  który ma ten serwer — więc baza, która wyciekłaby, nie wyniosłaby żadnych adresów. Na tym skrócie
  opiera się i potwierdzenie adresu, i list, który wpuszcza Cię z powrotem, gdy zapomnisz hasła;
- **Twój login**, czyli imię, pod którym grasz;
- **Twoje hasło jako skrót**, nigdy samo hasło;
- **Twoje zdjęcie**, jeśli je dodasz;
- język, w którym czytasz, oraz kiedy konto powstało i kiedy było ostatnio używane.

Zalogowanie trzyma się na urządzeniu **30 dni** od ostatniego użycia. **Wyloguj się** kasuje to, co
trzymała ta przeglądarka — sesję, identyfikator, imię i zapisane partie.

**Usuń zdjęcie** zdejmuje zdjęcie z serwera, kiedy zechcesz. **Nie ma przycisku, który kasuje całe
konto**; jeśli tego chcesz, adres niżej jest miejscem, żeby o to poprosić.

<a id="report"></a>

## Napisz, co poprawić

**Aplikacja jest w budowie i uwagi są mile widziane** — nie tylko wtedy, gdy coś się zepsuje.
Co przeszkadza, czego brakuje, co jest niejasne: wszystko się przyda.

Wybierz, co Ci wygodniej:

- ✉️ **[robmar@architectureofvibes.com](mailto:robmar@architectureofvibes.com)** — najprościej,
  nic nie trzeba zakładać.
- 🐘 **[@robmar na techhub.social](https://techhub.social/@robmar)**
- 🐙 **[Zgłoszenie na GitHubie](https://github.com/robmar-net/literaki/issues/new/choose)** —
  wymaga konta, ale nie zginie i widzą je inni gracze.

Pisz po polsku, angielsku, hiszpańsku lub ukraińsku — obojętnie w którym.

## Licencje

[Gra, słowniki i nazwa](Licenses) — po angielsku.

## Kontakt

[Robert Maron — dane kontaktowe](Kontakt)

---

*Kod źródłowy jest w prywatnym repozytorium. To repo istnieje dla tej wiki i dla zgłoszeń.*
