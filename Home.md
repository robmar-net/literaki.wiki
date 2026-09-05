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
**Dodaj bota** jest w poczekalni i widzi go tylko gospodarz. Są trzy:

- **Jagienka** — *„Dopiero się uczy — często przegapia okazje i gra krótko."*
- **Brynhildr** — *„Gra pospolitymi słowami, czasem coś przegapi."*
- **Grażyna** — *„Zna cały słownik i gra najlepszy ruch."*

Kilka rzeczy, które warto wiedzieć:

- **Bot gra tylko przy autowalidacji.** Nie kwestionuje słów i nie da się go posadzić przy stoliku
  z kwestionowaniem — poczekalnia mówi o tym w miejscu przycisku.
- **Ktoś przy stoliku musi być człowiekiem.** Stolik z samych botów się nie zacznie.
- **Bot gra w tę samą grę co Ty** — tym samym łączem, na tych samych zasadach i z tym samym
  zegarem. Nie widzi niczego, czego nie widzi gracz.
- **Jeśli bot zamilknie, przepada jego kolejka, a nie miejsce.** Gdy nie zagra przez minutę, serwer
  pasuje za niego; bot zostaje w grze i zachowuje punkty.

### Ile zdobywają punktów

Średni wynik przy stoliku dwuosobowym, po polsku, 200 partii na wiersz (2026-09-05). Wiersz mówi,
kto zdobywa; kolumna — przeciw komu:

| | z Jagienką | z Brynhildr | z Grażyną |
|---|---|---|---|
| **Jagienka** | 288 | 256 | 240 |
| **Brynhildr** | 393 | 359 | 342 |
| **Grażyna** | 480 | 442 | 433 |

**Poziom nie ma jednej średniej** — Jagienka zdobywa 288 przeciw sobie i 240 przeciw Grażynie, bo
silniejszy przeciwnik zabiera planszę i płytki, których jej brakowało. Kto wygrywa: Brynhildr bije
Jagienkę **98 razy na 100**, Grażyna bije Jagienkę **100 na 100**, a Brynhildr — **86 na 100**.

> [!NOTE]
> To boty przeciw botom — **nikt nie zmierzył bota przeciw człowiekowi.** Wynik gracza leży gdzieś
> między tymi wierszami. Boty są nowe i szczegóły jeszcze się zmienią.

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
