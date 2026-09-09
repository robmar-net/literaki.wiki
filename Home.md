# Literaki

> [!WARNING]
> **Projekt w budowie.** Literaki dopiero powstają: coś może nie działać, a wygląd
> jeszcze się zmieni. Przepraszamy — i dziękujemy za cierpliwość.

Krzyżówkowa gra w słowa, w której premię niesie **kolor pola, a nie litera** — i liczy się to, czy
kolor płytki **pasuje** do koloru pola. Dwóch do czterech graczy, zegar szachowy, cztery języki gry.
**Bez zakładania konta.**

### ▶ [Zagraj](https://literaki.fly.dev)

![Strona główna](images/home-pl.png)

## Jak zacząć

1. Wejdź na **[literaki.fly.dev](https://literaki.fly.dev)** i kliknij **Nowy stolik**.
2. Ustaw język, liczbę miejsc, zegar i [sprawdzanie słów](Zasady#checking) — każda opcja opisuje się
   na ekranie sama, a ustawienia pamiętają się z poprzedniego stolika.
3. Wybierz **kto może dołączyć**. *Tylko z zaproszeniem*: stolika nie ma na żadnej liście, wysyłasz
   link albo sześcioznakowy kod i sam zaczynasz partię. *Otwarty dla wszystkich*: stolik trafia na
   stronę główną, a partia rusza sama, gdy zbierze się komplet.
4. **Utwórz stolik** — trafiasz prosto do poczekalni, z linkiem i kodem do wysłania.

**Konta nie musisz zakładać**; z kontem wracasz do swoich partii na innym urządzeniu.

Na stronie głównej widać partie w toku — można je **oglądać**, nie siadając — oraz stoliki, które
czekają na graczy. Jest też przełącznik **Powiadomienia**: przeglądarka odezwie się, gdy
przyjdzie Twoja kolej, ktoś usiądzie, partia ruszy albo opadnie chorągiewka.

📖 **[Zasady gry](Zasady)** — kolory, mnożniki, bingo, wymiana i koniec partii.

![Stolik w trakcie gry](images/game-pl.png)

## Boty

Nie masz kompletu graczy? **Gospodarz stolika może posadzić na wolnym miejscu bota** — przycisk
**Dodaj bota** jest w poczekalni i widzi go tylko gospodarz.

- **Bot gra tylko przy autowalidacji.** Nie kwestionuje słów i nie da się go posadzić przy stoliku
  z kwestionowaniem — poczekalnia mówi o tym w miejscu przycisku.
- **Ktoś przy stoliku musi być człowiekiem.** Stolik z samych botów się nie zacznie.
- **Bot gra w tę samą grę co Ty** — tym samym łączem, na tych samych zasadach i z tym samym
  zegarem. Nie widzi niczego, czego nie widzi gracz.
- **Jeśli bot zamilknie, przepada jego kolejka, a nie miejsce.** Gdy nie zagra przez minutę, serwer
  pasuje za niego; bot zostaje w grze i zachowuje punkty.

### Sześć poziomów

Od najsłabszego. To są **te same liczby, które aplikacja pokazuje przy nazwie bota** — z partii
przeciw Brynhildr, po polsku, bo wynik bez podanego przeciwnika nic nie znaczy:

| poziom | punktów na partię z Brynhildr |
|---|---|
| **Janko** | ≈ 100 |
| **Gniewko** | ≈ 140 |
| **Jagienka** | ≈ 250 |
| **Brynhildr** | ≈ 360 |
| **Thalia** | ≈ 440 |
| **Grażyna** | ≈ 440 |

> [!WARNING]
> **Te liczby zmieniają się z dnia na dzień** — w grze zmienia się dużo i tabela wyżej może już być
> nieaktualna. **Aktualną liczbę każdy bot ma przy swojej nazwie w poczekalni**, i to jest źródło.

Ta sama Brynhildr przeciw Jankowi zdobywa **506**, a przeciw Grażynie **333**: ten sam bot, sto
siedemdziesiąt punktów różnicy. **Poziom nie ma jednej średniej** — silniejszy przeciwnik zabiera
planszę i płytki.

Trzy rzeczy, których tabela nie powie:

- **Janko i Gniewko są do nauki, a partia z nimi trwa wyraźnie dłużej.** Kładą mniej płytek na
  turę, więc worek pustoszeje wolniej i ruchów jest sporo więcej. To jedyna zmiana, którą czuć od
  razu.
- **Słabszy bot to nie jest bot, który gorzej widzi.** Widzi wszystkie ruchy, które widzi Grażyna —
  po prostu nie zagra tego najwyżej punktowanego. Bot naprawdę „przegapiający” kończy grając
  najgorszy możliwy ruch, co wygląda na zepsute, a nie na początkującego.
- **Thalia i Grażyna mają tę samą liczbę i to nie pomyłka.** Grażyna jest odrobinę silniejsza, ale
  różnica, która naprawdę je dzieli, to zamiar: Thalia **celowo** zostawia otwarte pola premii
  słownej — mniej więcej trzy razy częściej niż Grażyna — i płaci za to kilka punktów na partię.
  W aplikacji ma to dopisane przy nazwie.

> [!NOTE]
> To boty przeciw botom: **nikt nie zmierzył bota przeciw człowiekowi**, a wynik gracza leży gdzieś
> między tymi wierszami. Pomiar jest z polskiego stolika i przy innym języku — zwłaszcza dla Janka
> i Gniewka — liczby będą inne.

## Języki

| | |
|---|---|
| **Interfejs** — 6 | polski · english · українська · français · deutsch · español |
| **Gra** — litery i słownik — 4 | polski (SJP) · english (ENABLE1) · español (RLA) · українська (spell-uk) |

Język interfejsu wybierasz dla siebie i pamięta go przeglądarka. Język gry ustala się przy
zakładaniu stolika i obowiązuje wszystkich, którzy przy nim siedzą — to on decyduje o literach, ich
wartościach i słowniku.

## Skąd się biorą płytki

Rozdanie jest przesądzone, **zanim padnie pierwsza płytka**, i serwer ogłasza to, zanim zobaczy
jakikolwiek ruch. Po partii przeglądarka sama sprawdza, że się zgadza.

🎲 **[Jak losujemy płytki](Losowanie)** — wzór, algorytmy i jak sprawdzić partię samemu.

## Twoje dane

Konta nie ma i nie ma czego kasować. Co jest:

- **imię, które podasz**, i identyfikator gracza — trzymane w Twojej przeglądarce (`localStorage`);
- **stan stolika i czat** — na serwerze, i **giną razem ze stolikiem**;
- **prawo powrotu** do stolika wygasa po **24 godzinach**, porzucone stoliki są sprzątane po **48**;
- **logi serwera** — nie są nigdzie wysyłane; hosting (fly.io) trzyma je przeszukiwalnie przez
  **7 dni** i żadnej dłuższej retencji nie deklaruje.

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
