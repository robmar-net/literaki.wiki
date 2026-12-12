# Zasady

Literaki to gra w układanie słów na planszy 15×15. Wyróżnia ją jedno: **premię niesie
kolor pola, a liczy się dopasowanie** — nie samo pole i nie sama litera.

## Kolory — o to w tej grze chodzi

Płytka położona na kolorowym polu jest warta **trzy razy tyle**, jeśli **jej kolor zgadza się
z kolorem pola**. Płytka w innym kolorze liczy się normalnie: **nie ma za to żadnej kary**.

Kolor płytki nie jest przypadkowy — wynika wprost z jej wartości:

| Wartość | Kolor | Ile | Płytki |
|---|---|---|---|
| **1** | żółty | **52** | ![A E I N O R S W Z](images/tiles-pl-yellow.png) |
| **2** | zielony | **25** | ![C D K L M P T Y](images/tiles-pl-green.png) |
| **3** | niebieski | **12** | ![B G H J Ł U](images/tiles-pl-blue.png) |
| **5** | czerwony | **9** | ![Ą Ć Ę F Ń Ó Ś Ź Ż](images/tiles-pl-red.png) |
| **0** | biały | **2** | ![blank](images/tiles-pl-white.png) Blank — bez koloru, nie łapie premii literowej. |

**Razem 100.** W trakcie partii nie musisz liczyć w pamięci: przycisk **Pozostało** pokazuje
pełną pulę bez tego, co leży na planszy i co masz na stojaku.

To są **wszystkie** płytki, jakie polski worek zawiera. Liter **q**, **v** i **x** nie ma w nim
wcale — nie mają płytki, więc nie da się ich położyć, także blankiem.

## Pola słowne

Pola oznaczone **2×** i **3×** mnożą **całe słowo**, niezależnie od koloru. Jeśli jedno słowo
zahacza o dwa pola 2×, mnożniki się **składają**: wynik jest ×4, nie ×2.

Premia z pola działa **raz** — tylko w ruchu, który to pole zakrył. Kolejne słowa przechodzące przez
zajęte pole liczą się już bez niej.

## Stojak, worek i bingo

- Stojak: **7 płytek**, uzupełniany do siedmiu po każdym ruchu, póki są w worku.
- W worku na start: wszystkie **100 płytek** z tabeli wyżej.
- Położenie w jednym ruchu **wszystkich siedmiu płytek** to **bingo**: **+50 punktów**, doliczane
  **po** mnożnikach słownych.

## Wymiana

Wymiana płytek to **ruch**, a nie darmowe pominięcie kolejki — kosztuje kolejkę tak samo jak
położenie słowa. Ma dwa ograniczenia:

- najwyżej **3 wymiany na całą partię**, dla każdego gracza;
- w worku musi być **co najmniej 7 płytek** — inaczej wymiana jest niedostępna.

<a id="checking"></a>

## Sprawdzanie słów

Zakładając stolik wybierasz jeden z dwóch trybów, i obowiązuje on wszystkich przy stole.

**Autowalidacja** — *nie da się położyć słowa spoza słownika*, chyba że przyjmie je
następny gracz (niżej). Podpowiedź legalności jest włączona,
więc widzisz, czy słowo przejdzie, zanim je zatwierdzisz.

**Kwestionowanie słów** — *następny gracz może zakwestionować słowo*. Błędne zakwestionowanie
kosztuje kolejkę. Podpowiedź legalności jest wyłączona: ryzyko jest po obu stronach, jak przy stole
z prawdziwymi płytkami.

### Słowo spoza listy

Przy autowalidacji, gdy przy stoliku nie ma bota, słowo spoza listy nie musi przepaść. Gra pyta,
czy zdać się na decyzję następnego gracza. Gdy następny gracz wejdzie na planszę, zobaczy okno: kto
zagrał, jakie słowa powstały i które są spoza listy. Może przyjąć słowo albo go nie przyjąć.

- **Przyjmuję:** słowo zostaje z punktami, a następny gracz gra swoją turę. Jeśli słowo kończy
  płytki gracza przy pustym worku, partia się kończy.
- **Nie przyjmuję:** ruch wraca i gracz zagrywa inaczej. Wszyscy przy stoliku widzieli już jego
  litery.
- W jednej turze można tak zrobić najwyżej 2 razy. W następnej turze liczy się od nowa.
- Zakładający stolik wybiera w opcji **Słowa spoza listy**: „Decyduje następny gracz” (domyślnie)
  albo „Odrzucane od razu”.

### Który słownik decyduje

Dla polskiego, zakładając stolik, wybierasz jedną z trzech list słów. Domyślna jest **STANDARD**, a
obok niej **BROAD** — obie budujemy sami: STANDARD bez form dawnych, BROAD razem z nimi. Trzecia to
**SJP**, lista z sjp.pl, i zostaje do wyboru. Ekran zakładania stolika pamięta listę z Twojego
ostatniego stolika, a Salony grają na STANDARD. Stolik zostaje przy swojej liście do końca gry.
Słowa sprawdza lista stolika; boty oprócz Żubra układają z niej tylko popularne słowa —
[więcej na stronie o botach](Boty).

Jak powstały nasze listy i według jakich kryteriów oceniane było każde słowo, opisuje
[wiki projektu słownikowego](https://github.com/robmar-net/literaki-slownik/wiki). Warunki licencji
są na ekranie „Licencje” w aplikacji.

## Zegar

Stolik może mieć zegar albo nie. Jeśli ma, każdy gracz dostaje budżet na całą partię, a zegar
odlicza go tylko w jego turach. Kto przekroczy czas, odpada z partii i nie może jej wygrać —
punkty zostają, ale wygrać już nie można.

Przy dłuższych zegarach dochodzi osobny limit na jeden ruch, niezależny od budżetu. Warianty i ich
czasy widać przy zakładaniu stolika i w Pomocy, w temacie „Zegar" — tam są zawsze aktualne.

## Koniec partii i punktacja końcowa

Partia kończy się na jeden z trzech sposobów:

1. **ktoś wychodzi** — pozbywa się wszystkich płytek ze stojaka, gdy worek jest już pusty;
2. **cisza** — każdy grający pod rząd dwa razy spasował;
3. **zostaje jeden gracz** — pozostali się poddali albo opadła im chorągiewka.

Potem liczy się końcowe punkty:

- każdy **odejmuje** od swojego wyniku sumę płytek, które zostały mu na stojaku;
- kto wyszedł, **dodaje** sobie sumę płytek pozostałych u wszystkich innych.

Przegrany czas to nie jest spasowanie i nie liczy się do ciszy. Komu **opadła chorągiewka**, ten
partii nie wygra, tak samo jak ten, kto się **poddał** — nawet prowadząc.

---

Nie wiesz, jak zacząć? [Strona startowa](Home). Coś się nie zgadza z tym, co widzisz w grze?
[Zgłoś to](https://github.com/robmar-net/literaki/issues/new/choose) — opis zasad też bywa błędny.
