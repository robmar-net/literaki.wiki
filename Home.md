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
2. Ustaw stolik — pięć rzeczy, wszystkie na jednym ekranie:
   - **Język** gry: polski, english, español albo українська;
   - **Sprawdzanie słów**: *Autowalidacja* albo *Kwestionowanie słów* — [co to znaczy](Zasady#checking);
   - **Liczba miejsc**: 2, 3 albo 4;
   - **Zegar**: *Bez zegara*, *Szybka* (5 min + 10 s), *Godzinna* (1 h), *Korespondencyjna* (24 h)
     albo *Własna*. To budżet na **całą partię** dla każdego gracza, a nie na ruch;
   - **Twoje imię** — tyle wystarczy, konta nie ma.
3. Kliknij **Utwórz stolik** i wyślij link znajomym. Kto wejdzie, ten siada.

Partie w toku widać na stronie głównej i można je **oglądać**, nie siadając do stolika. Jest też
przełącznik **Powiadomienia**: przeglądarka odezwie się, gdy przyjdzie Twoja kolej, ktoś usiądzie,
partia ruszy albo opadnie chorągiewka.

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

Od najsłabszego. Pomiar z 2026-09-07 przy stoliku dwuosobowym, po polsku:

| poziom | punktów na partię | ruchów w partii | z Grażyną |
|---|---|---|---|
| **Janko** | 149 | 64 | 86 |
| **Gniewko** | 197 | 48 | 129 |
| **Jagienka** | 281 | 35 | 234 |
| **Brynhildr** | 364 | 27 | 337 |
| **Thalia** | 431 | 23 | 406 |
| **Grażyna** | 433 | 23 | 433 |

**Poziom nie ma jednej średniej**, i o tym mówi ostatnia kolumna: „punktów na partię" to wynik
przeciw sobie samemu, a „z Grażyną" — ten sam bot przy stoliku z najsilniejszym. W drugą stronę
działa tak samo: Grażyna sama ze sobą zdobywa 433, a przeciw Jankowi **583**, bo słabszy przeciwnik
oddaje jej planszę i płytki. Kto wygrywa: Grażyna bije Thalię **60 razy na 100**, Brynhildr
**87 na 100**, a Jagienkę i słabszych praktycznie zawsze.

Trzy rzeczy, których tabela nie powie:

- **Janko i Gniewko są do nauki, a partia z nimi trwa dwa-trzy razy dłużej** — 64 i 48 ruchów wobec
  23. Kładą mniej płytek na turę, więc worek pustoszeje wolniej. To jedyna zmiana, którą czuć od
  razu.
- **Słabszy bot to nie jest bot, który gorzej widzi.** Widzi wszystkie ruchy, które widzi Grażyna —
  po prostu nie zagra tego najwyżej punktowanego. Bot naprawdę „przegapiający" kończy grając
  najgorszy możliwy ruch, co wygląda na zepsute, a nie na początkującego.
- **Thalia to nie słabsza Grażyna.** Ma pod spodem dokładnie to samo i oddaje jakieś dwa punkty na
  partię **celowo**, żeby otwierać pola premiowane dla pozostałych graczy: robi to w **20%** swoich
  tur, wobec 7% u Grażyny. Jest po to, żeby na planszy działo się więcej.

> [!NOTE]
> **Aktualną liczbę punktów każdy bot ma przy nazwie w poczekalni** — tam jest źródło, tabela wyżej
> to kopia z konkretnego dnia. To boty przeciw botom: **nikt nie zmierzył bota przeciw człowiekowi**,
> a wynik gracza leży gdzieś między tymi wierszami. Pomiar jest z polskiego stolika i przy innym
> języku — zwłaszcza dla Janka i Gniewka — liczby będą inne.

## Języki

| | |
|---|---|
| **Interfejs** — 6 | polski · english · українська · français · deutsch · español |
| **Gra** — litery i słownik — 4 | polski (SJP) · english (ENABLE1) · español (RLA) · українська (spell-uk) |

Język interfejsu wybierasz dla siebie i pamięta go przeglądarka. Język gry ustala się przy
zakładaniu stolika i obowiązuje wszystkich, którzy przy nim siedzą — to on decyduje o literach, ich
wartościach i słowniku.

## Twoje dane

Konta nie ma i nie ma czego kasować. Co jest:

- **imię, które podasz**, i identyfikator gracza — trzymane w Twojej przeglądarce (`localStorage`);
- **stan stolika i czat** — na serwerze, i **giną razem ze stolikiem**;
- **prawo powrotu** do stolika wygasa po **24 godzinach**, porzucone stoliki są sprzątane po **48**;
- **logi serwera** — nie są nigdzie wysyłane; hosting (fly.io) trzyma je przeszukiwalnie przez
  **7 dni** i żadnej dłuższej retencji nie deklaruje.

<a id="report"></a>

## Coś nie działa?

Załóż zgłoszenie: **[Issues](https://github.com/robmar-net/literaki/issues/new/choose)**.
Pisz po polsku, angielsku, hiszpańsku lub ukraińsku — obojętnie w którym.

## Licencje

[Gra, słowniki i nazwa](Licenses) — po angielsku.

## Kontakt

[Robert Maron — dane kontaktowe](Kontakt)

---

*Kod źródłowy jest w prywatnym repozytorium. To repo istnieje dla tej wiki i dla zgłoszeń.*
