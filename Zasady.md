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
wcale — polski słownik ich nie potrzebuje, więc nie mają płytki i nie da się ich położyć.

## Pola słowne

Pola oznaczone **2×** i **3×** mnożą **całe słowo**, niezależnie od koloru. Jeśli jedno słowo
zahacza o dwa pola 2×, mnożniki się **składają**: wynik jest ×4, nie ×2.

Premia z pola działa **raz** — tylko w ruchu, który to pole zakrył. Kolejne słowa przechodzące przez
zajęte pole liczą się już bez niej.

## Stojak, worek i bingo

- Stojak: **7 płytek**, uzupełniany do siedmiu po każdym ruchu, póki są w worku.
- W worku na start: wszystkie **100 płytek** z tabeli wyżej.
- Zużycie w jednym ruchu **całego stojaka** to **bingo**: **+50 punktów**, doliczane
  **po** mnożnikach słownych. Przy pełnym stojaku to siedem płytek.

## Wymiana

Wymiana płytek to **ruch**, a nie darmowe pominięcie kolejki — kosztuje kolejkę tak samo jak
położenie słowa. Ma dwa ograniczenia:

- najwyżej **3 wymiany na całą partię**, dla każdego gracza;
- w worku musi być **co najmniej 7 płytek** — inaczej wymiana jest niedostępna.

<a id="checking"></a>

## Sprawdzanie słów

Zakładając stolik wybierasz jeden z dwóch trybów, i obowiązuje on wszystkich przy stole.

**Autowalidacja** — *nie da się położyć słowa spoza słownika*. Podpowiedź legalności jest włączona,
więc widzisz, czy słowo przejdzie, zanim je zatwierdzisz.

**Kwestionowanie słów** — *następny gracz może zakwestionować słowo*. Błędne zakwestionowanie
kosztuje kolejkę. Podpowiedź legalności jest wyłączona: ryzyko jest po obu stronach, jak przy stole
z prawdziwymi płytkami.

## Przyciski pod planszą

Na wąskim ekranie **pięć z sześciu przycisków to same znaki, bez podpisów** — słowa pojawiają się
obok znaków dopiero na szerokim oknie. Wyjątkiem jest zielony **Zatwierdź**, który podpis nosi
zawsze. Dlatego ten spis jest tutaj.

![Przyciski pod planszą](images/actions-pl.png)

W tej kolejności, od lewej:

| | co robi |
|---|---|
| **Zatwierdź** | zagrywa ułożone słowo. ⚠️ **Napis nie zawsze jest tym czasownikiem**: gdy układ nie jest poprawnym ruchem, przycisk pisze *Ruch nieprawidłowy*, a gdy któregoś ze słów nie ma w słowniku — *Nie ma takiego słowa:* i wypisuje które. Gdy wszystko gra, pokazuje liczbę punktów. |
| **↺ Cofnij** | zdejmuje z planszy **cały ułożony układ naraz** — patrz niżej |
| **⇄ Wymień** | wymienia płytki. Te do oddania wskazujesz **na stojaku**, a nie kładąc je na planszy. W trakcie wysyłania przycisk pokazuje **…** |
| **⇥ Pas** | oddajesz kolejkę, nic nie zagrywając |
| **⚑ Zakwestionuj** | kwestionuje słowo poprzednika. Jako jedyny ma obwódkę zamiast wypełnienia, i działa tylko przy [kwestionowaniu słów](#checking) |
| **⚄ Tasuj** | przestawia płytki na stojaku w losowej kolejności. **To nie jest ruch** — nie kosztuje kolejki i działa także wtedy, gdy nie jest Twoja kolej |

> [!NOTE]
> **Cztery z nich pytają, zanim zużyją kolejkę** — Zatwierdź, Wymień, Pas i Zakwestionuj.
> **Cofnij, Przywróć i Tasuj nie pytają o nic**, bo niczego nie wysyłają: zmieniają tylko to, co masz
> przed sobą, i zawsze możesz to odkręcić.

### Zdejmowanie liter z planszy: Cofnij i Przywróć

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

## Koniec partii i punktacja końcowa

Partia kończy się na jeden z dwóch sposobów:

1. **ktoś wychodzi** — pozbywa się wszystkich płytek ze stojaka, gdy worek jest już pusty;
2. **cisza** — każdy grający pod rząd dwa razy spasował.

Potem liczy się końcowe punkty:

- każdy **odejmuje** od swojego wyniku sumę płytek, które zostały mu na stojaku;
- kto wyszedł, **dodaje** sobie sumę płytek pozostałych u wszystkich innych.

Przegrany czas to nie jest spasowanie i nie liczy się do ciszy. Komu **opadła chorągiewka**, ten
partii nie wygra, tak samo jak ten, kto się **poddał** — nawet prowadząc.

---

Nie wiesz, jak zacząć? [Strona startowa](Home). Coś się nie zgadza z tym, co widzisz w grze?
[Zgłoś to](https://github.com/robmar-net/literaki/issues/new/choose) — opis zasad też bywa błędny.
