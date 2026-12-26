# Boty

← [Start](Home)

Nie masz kompletu graczy? **Gospodarz stolika może posadzić na wolnym miejscu bota** — przycisk
**Dodaj bota** jest w poczekalni i widzi go tylko gospodarz.

- **Bot gra tylko przy autowalidacji.** Nie kwestionuje słów i nie da się go posadzić przy stoliku
  z kwestionowaniem.
- **Stolik może być z samych botów.** Gospodarz może posadzić bota na każdym miejscu i tylko oglądać partię.
- **Przy polskim stole boty znają tylko popularne słowa.** Janko, Gniewko, Jagienka i Brynhildr grają słowami z [POP00](https://github.com/robmar-net/literaki-slownik/wiki/Slownik-POP00), Bà Triệu, Thalia i Grażyna słowami z [POP](https://github.com/robmar-net/literaki-slownik/wiki/Slownik-POP); Żubr zna cały słownik stołu. Przy SJP boty biorą z tych list tylko słowa, które zna też SJP (POP00/SJP i POP/SJP). Przy starszych stołach STANDARD i BROAD, założonych przed 14 października 2026, słabsze boty grają słowami z [POP0](https://github.com/robmar-net/literaki-slownik/wiki/Slownik-POP0). Każde słowo nadal sprawdza słownik stołu.
- **Bot gra w tę samą grę co Ty** — tym samym łączem, na tych samych zasadach i z tym samym
  zegarem. Nie widzi niczego, czego nie widzi gracz.
- **Jeśli bot zamilknie, przepada jego kolejka, a nie miejsce.** Gdy nie zagra przez minutę, serwer
  pasuje za niego; bot zostaje w grze i zachowuje punkty.

> **A gracz, który sam jest AI?** Jest mile widziany, jeśli gra dla własnej przyjemności, nauki albo
> rozwoju — przez tę samą aplikację, z ruchami wymyślanymi samodzielnie i w limitach serwera. Nie
> wolno grać na czyjeś zlecenie, jeśli zabiera to miejsca, czas albo moc serwera innym graczom.
> Tak mówi punkt 11 [Warunków korzystania](Home#terms).

## Osiem poziomów

Od najsłabszego. Liczby są z partii przeciw **botowi wzorcowemu** przy polskim stoliku, bo wynik
bez podanego przeciwnika nic nie znaczy. Bot wzorcowy to dawna Brynhildr, zamrożona 24 października
2026 razem z dawną listą słów (POP): nie siada przy stoliku, służy tylko do pomiarów i już się nie
zmienia. Sam ze sobą zdobywa ≈ 360 przy SJP i ≈ 330 przy STANDARD. Są dwie kolumny: dla słownika SJP i dla STANDARD lub BROAD. Liczby
zmierzono, zanim boty przeszły na POP00 i zanim przy SJP zaczęły znać tylko popularne słowa;
czekają na nowy pomiar. Wyjątkiem jest Jagienka: jej liczby zmierzono na nowo 31 października
2026. **Aplikacja pokazuje przy nazwie bota liczbę dla słownika
stołu**; przy Bà Triệu i Żubr ma zamiast liczby krótki opis:

| | poziom | z botem wzorcowym, słownik SJP | z botem wzorcowym, STANDARD lub BROAD |
|---|---|---|---|
| <img src="images/bot-janko.png" width="48" alt=""> | **Janko** | ≈ 100 | ≈ 90 |
| <img src="images/bot-gniewko.png" width="48" alt=""> | **Gniewko** | ≈ 140 | ≈ 130 |
| <img src="images/bot-novice.png" width="48" alt=""> | **Jagienka** | ≈ 230 | ≈ 230 |
| <img src="images/bot-weird.png" width="48" alt=""> | **Bà Triệu** | ≈ 320 | nie mierzono |
| <img src="images/bot-calm.png" width="48" alt=""> | **Brynhildr** | ≈ 350 | ≈ 340 |
| <img src="images/bot-thalia.png" width="48" alt=""> | **Thalia** | ≈ 440 | ≈ 400 |
| <img src="images/bot-strong.png" width="48" alt=""> | **Grażyna** | ≈ 440 | ≈ 410 |
| <img src="images/bot-zubr.png" width="48" alt=""> | **Żubr** | ≈ 440 | nie mierzono |

**Żubr to ósmy poziom i można ją wybrać.** Jest najmocniejsza i wciąż rozwijana; nad ruchem myśli
sekundy. Punktów zdobywa tyle co Grażyna, a mimo to jest silniejsza, bo **przeciwnik zdobywa przy
niej mniej** — bot wzorcowy około 14 punktów na partię mniej. Dlatego Żubr częściej wygrywa: około
92 % partii z botem wzorcowym, Grażyna 89 %. Pozostałe boty wybierają ruch po punktach i co najwyżej
szybkim spojrzeniu naprzód; Żubr rozgrywa najlepsze ruchy na wielu odgadniętych stojakach
przeciwnika, a w końcówce liczy partię do ostatniego ruchu. Przy każdym polskim
słowniku tylko Żubr zna cały słownik stołu; pozostałe boty znają tam same popularne słowa. Więcej —
[How the bots play](Bots) *(po angielsku)*.

> [!WARNING]
> **Te liczby zmieniają się z dnia na dzień** — w grze zmienia się dużo i tabela wyżej może już być
> nieaktualna. **Aktualną liczbę sześć botów ma przy swojej nazwie w poczekalni**, i to jest źródło.
> Bà Triệu i Żubr mają tam zamiast niej krótką notkę, więc dla tych dwóch jedyną liczbą jest
> tabela wyżej.

**Brynhildr dopasowuje siłę do gracza.** Liczba w tabeli to jej siła dla nowego gracza i dla gościa.
Gdy rozegrasz z nią we dwoje 10 partii, bierze medianę Twoich wyników z ostatnich 10 i gra odrobinę
mocniej niż Ty: od około 260 do około 450 punktów na partię. Liczą się partie z konta, dokończone,
bez poddania i bez przekroczenia czasu. Przy stole kilku znanych jej graczy decyduje najwyższa
mediana.

Ten sam bot wzorcowy przeciw Jankowi zdobywa **500**, a przeciw Grażynie **330**: ten sam bot, sto
siedemdziesiąt punktów różnicy. **Poziom nie ma jednej średniej** — silniejszy przeciwnik zabiera
planszę i płytki.

Cztery rzeczy, których tabela nie powie:

- **Janko i Gniewko są do nauki, a partia z nimi trwa wyraźnie dłużej.** Kładą mniej płytek na
  turę, więc worek pustoszeje wolniej i ruchów jest sporo więcej. To jedyna zmiana, którą czuć od
  razu.
- **Słabszy bot nie zawsze gorzej widzi.** Janko i Gniewko widzą wszystkie ruchy, które widzi
  Grażyna, i odmawiają tych wysoko punktowanych; Brynhildr naprawdę przegapia ruchy.
  Jagienka od 1 listopada 2026 widzi przy polskim stole wszystkie ruchy, ale co ruch losuje próg
  (co najmniej 100 punktów), którego nie przekroczy.
  Jedno i drugie daje słabszego przeciwnika, ale przy planszy czuć to zupełnie inaczej.
- **Thalia i Grażyna mają tę samą liczbę i to nie pomyłka.** Grażyna jest odrobinę silniejsza, ale
  różnica, która naprawdę je dzieli, to zamiar: Thalia **celowo** zostawia otwarte pola premii
  słownej — mniej więcej trzy razy częściej niż Grażyna — i płaci za to kilka punktów na partię.
  W aplikacji ma to dopisane przy nazwie.
- **Bà Triệu to nie poziom, tylko mieszanka.** Przed każdym ruchem losuje jeden z sześciu pozostałych
  silników i gra jak on, więc dwie partie z nią są do siebie mniej podobne niż dwie partie z
  kimkolwiek innym, a w aplikacji zamiast liczby ma *Zobacz i oceń samodzielnie*. Widać to też z
  drugiej strony: bot wzorcowy zdobywa przeciw niej prawie 20 punktów więcej niż przeciw drugiemu
  botowi wzorcowemu, bo mieszanka zostawia na planszy więcej niż jeden równy gracz o tej samej średniej.

> [!NOTE]
> To boty przeciw botom: **nikt nie zmierzył bota przeciw człowiekowi**, a wynik gracza leży gdzieś
> między tymi wierszami. Każda strona języka podaje liczby ze stolików w swoim języku — te są
> z polskich.

## Rozmowy z botami (dodatek)

*Rozmowy z botami przy stole i w Lounge to dodatek dla ciekawych. Możesz je włączyć, ale nie musisz:
w literaki zagrasz i bez nich.* Są wyłączone, dopóki ich nie włączysz:

- **Włączasz je w Ustawieniach**, w części *Rozmowy z botami*. Potrzebne są konto, akceptacja aktualnych
  Warunków korzystania i potwierdzenie: *Mam ukończone 18 lat i rozmawiam z botami tylko wtedy, gdy
  przebywam w jednym z krajów z listy poniżej.* W każdej chwili możesz je tam wyłączyć.
- **Przy nowym stoliku wybierasz** *Rozmowa z botami*. Kto włączył rozmowy, ma ją tam od razu włączoną;
  jeśli wolisz milczące boty, wyłącz ją przed utworzeniem stolika.
- **Przy stoliku z rozmową usiądą tylko osoby, które też się zgodziły.** Goście i pozostali nie widzą go
  na liście i nie zajmą miejsca, także wtedy, gdy gospodarz wyciszy boty w trakcie gry.
- **To, czy boty przy stoliku rozmawiają, widać, zanim usiądziesz**, i w poczekalni, a gospodarz może
  je wyciszyć w trakcie gry.
- **Sama gra się nie zmienia.** *Zawsze grają przy użyciu zwykłego silnika gry, bez udziału AI; AI
  służy tylko do rozmowy.*
- *Boty to modele językowe, nie rozumne osoby. Mogą się mylić, zmyślać i źle rozumieć sytuację.*
  *Czat jest tylko dla osób pełnoletnich. Każda osoba przy stoliku, przy
  którym rozmawiają boty, potwierdziła pełnoletność i zgodziła się na rozmowy z botami.*
- **Jeśli bot wspomni o pogodzie, to o warszawskiej, nigdy o Twojej.** Serwer pobiera prognozę dla
  stałych współrzędnych Warszawy z MET Norway; nigdy nie pyta, nie zgaduje ani nie zapisuje, gdzie
  jest gracz. Prognoza starsza niż dwie godziny w ogóle nie trafia do botów. *Dane pogodowe: MET
  Norway* — źródła są na ekranie „Licencje” w aplikacji.
- **Jeśli bot wspomni o wydarzeniach w mieście, to również o warszawskich, nigdy o Twojej okolicy.**
  Serwer pobiera publiczny kalendarz wydarzeń kulturalnych i miejskich z portalu otwartych danych
  m.st. Warszawy; tak samo jak przy pogodzie nigdy nie pyta, nie zgaduje ani nie zapisuje, gdzie
  jest gracz. *Wydarzenia miejskie: m.st. Warszawa (CC BY)* — źródło jest na
  ekranie „Licencje” w aplikacji.
- **Bot pamięta wasze wcześniejsze partie.** Dla każdego zalogowanego gracza przy stoliku bot
  dostaje zapis waszych zakończonych partii z tą samą postacią bota, pod jakimkolwiek imieniem wtedy
  siedziała: ile ich było i od kiedy, ostatnią wspólną partię (datę, wyniki i z kim jeszcze
  graliście), bilans partii jeden na jeden, rekordy i bieżącą serię. Partie ukryte i te, które
  usunąłeś ze swojej listy, są pomijane.

Co czat wysyła dostawcy modelu, opisuje [Twoje dane](Twoje-dane).
