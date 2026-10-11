# Jak losujemy płytki

**Cały strumień losowy używany w partii jest ustalony, zanim zostanie dobrana pierwsza płytka**, a
serwer ogłasza to publicznie, zanim zobaczy jakikolwiek ruch. Nie może więc później zmienić wyników
losowania w reakcji na to, jak idzie gra.

Konkretne płytki wynikają z dwóch rzeczy: z tego strumienia i z aktualnego stanu worka — a stan
worka zależy również od graczy, bo wymienione płytki wracają do worka. **Przesądzony jest strumień,
a nie z góry cała kolejność płytek.**

Ta strona mówi, skąd bierze się losowość, jakim wzorem liczone jest rozdanie, jak sprawdzić partię
samemu — i czego to sprawdzenie **nie** obejmuje.

## Co widać w grze

**W trakcie partii**, na karcie stolika, jest **„Zobowiązanie do tego rozdania”** — 64 znaki.
To skrót [SHA-256](https://pl.wikipedia.org/wiki/SHA-2) liczb, z których liczone jest rozdanie.
Serwer opublikował go, **zanim rozdał choć jedną płytkę**. Skopiuj go, jeśli chcesz sprawdzać: to
jedyna kopia, która jest naprawdę Twoja.

**Po partii**, na ekranie wyniku, jest **„Dowód, że rozdanie ustalono, zanim je rozdano”**. Serwer
ujawnia tam **materiał** — wyjściowe liczby — a **Twoja przeglądarka sama** liczy z niego SHA-256 i
porównuje z zobowiązaniem. Napis „Zgadza się” jest odpowiedzią przeglądarki, a nie naszą deklaracją.

To jest [zobowiązanie bitowe](https://pl.wikipedia.org/wiki/Zobowi%C4%85zanie_bitowe): zamknięta
koperta, ogłoszona przed rozdaniem i otwarta po nim. ⚠️ **Koperta mówi, co było w środku — nie mówi,
co serwer z tą zawartością zrobił.** Do tej różnicy wracamy na końcu strony i jest ona ważna.

## Skąd bierze się losowość

Materiał powstaje z trzech rodzajów danych i **żadna ze stron nie kontroluje ich wszystkich**:

| składnik | ile | skąd |
|---|---|---|
| sekret serwera | 32 bajty | systemowy generator kryptograficzny, losowany **przy zakładaniu stolika** — zanim dotrze pierwsze ziarno gracza |
| ziarno gracza | po 16 bajtów **z każdego miejsca** | Twoja przeglądarka, [`crypto.getRandomValues`](https://developer.mozilla.org/pl/docs/Web/API/Crypto/getRandomValues), świeże za każdym razem, gdy siadasz; przy miejscu bota — serwer |
| identyfikator stolika | 16 bajtów | UUID stolika |

**Nieprzewidywalność bierze się z pierwszych dwóch.** Identyfikator stolika nie jest tu źródłem
losowości — jest przewidywalny i publiczny. Pełni rolę soli: oddziela od siebie partie, więc dwa
stoliki, które jakimś cudem zgodziłyby się co do całej reszty, i tak rozdałyby inaczej.

## Wzór

Materiał to te bajty sklejone w jednym, ustalonym porządku — miejsca rosnąco:

```
materiał     = sekret_serwera(32) ‖ ziarno[0](16) ‖ … ‖ ziarno[n−1](16) ‖ id_stolika(16)

zobowiązanie = SHA-256(materiał)                    ← publikowane przed rozdaniem
ziarno_gry   = HKDF-SHA-256(materiał, sól = id_stolika, etykieta = "literaki-v1", 32 bajty)
generator    = ChaCha8(ziarno_gry)
```

Przy dwóch miejscach materiał ma 80 bajtów (160 znaków szesnastkowych), przy trzech 96, przy
czterech 112.

Worek na starcie jest ułożony **bez losowania**: kopie każdej litery po kolei, w tej samej
kolejności w każdej partii. Losowanie zaczyna się dopiero przy dobieraniu, i jest to
[tasowanie Fishera–Yatesa](https://en.wikipedia.org/wiki/Fisher%E2%80%93Yates_shuffle):

```
dobierając kolejną płytkę z m pozostałych w worku:
    j = (generator.Uint64() >> 32) mod m
    zamień worek[j] z worek[m−1]
    dobrana płytka = worek[m−1]
```

Jedno 64-bitowe słowo generatora na jedną płytkę, górne 32 bity, zwykłe modulo. Kolejne dobrania
przez całą partię idą z tego samego generatora, jedno po drugim.

> [!NOTE]
> **To nie jest uproszczony pseudokod.** Powyższy zapis to dokładnie ta arytmetyka, którą wykonuje
> serwer — po to jest opublikowany, żeby dało się go odtworzyć bajt w bajt w innym języku. Dlatego
> opisujemy poniżej także jego znaną słabość, zamiast ją zaokrąglić.

**Zwykłe modulo jest odrobinę nierównomierne i jest to świadoma decyzja.** Skoro 2³² nie dzieli się
równo przez `m`, kilka indeksów wypada minimalnie częściej niż pozostałe. Przewaga jest ograniczona
przez **2,2 · 10⁻⁸** — mniej niż jeden na czterdzieści milionów, przy około stu dobraniach w całej
partii.

Metoda bez tego obciążenia istnieje (rejection sampling) i **świadomie jej nie użyliśmy**: jest
wyraźnie trudniejsza do odtworzenia bajt w bajt w innym języku, a odtwarzalność jest dokładnie tą
własnością, dla której ten wzór w ogóle publikujemy. Reguła jest **zamrożona** — jej zmiana
zmieniłaby każdą partię rozegraną do tej pory.

Przy wymianie **najpierw dobierasz, a dopiero potem oddane płytki wracają na koniec worka** — więc
nie da się dobrać z powrotem tej, którą się właśnie oddało. To także powód, dla którego kolejność
płytek nie jest przesądzona z góry: wymiany zmieniają zawartość worka w trakcie gry.

**Poza materiałem nic tu nie wchodzi.** Ani zegar, ani adres, ani kolejność kliknięć: ten sam
materiał i te same ruchy dają dokładnie tę samą sekwencję płytek.

## Jak sprawdzić partię samemu

Przeglądarka liczy to za Ciebie, ale nie musisz jej wierzyć:

1. **W trakcie partii** skopiuj zobowiązanie z karty stolika (64 znaki).
2. **Po partii** skopiuj „Materiał, ujawniony na koniec”.
3. Policz skrót u siebie — w terminalu (macOS albo Linux):

```
echo -n MATERIAŁ | xxd -r -p | shasum -a 256
```

Wynik musi być identyczny z zobowiązaniem z punktu 1. To sprawdza jedną, konkretną rzecz:
**materiał ujawniony po partii jest tym samym, do którego serwer zobowiązał się przed rozdaniem.**

## Czego to **nie** dowodzi

Lepiej wiedzieć, gdzie ten dowód się kończy. Cztery rzeczy, pierwsza najważniejsza:

- 🔴 **Że serwer rzeczywiście rozdawał płytki z tego materiału i tym algorytmem.** Zobowiązanie
  potwierdza niezmienność materiału; **nie odtwarza przebiegu rozdawania**. Serwer, który ogłosiłby
  zobowiązanie, a potem dobierał płytki skądinąd, przeszedłby to sprawdzenie tak samo.
  Materiał **wystarcza**, żeby razem z listą ruchów odtworzyć całą partię od zera i porównać ją z
  tym, co faktycznie padło — ale **nic w aplikacji dziś tego nie robi**. Narzędzie do tego jest
  zaplanowane i nie istnieje, i dopóki nie istnieje, ten punkt zostaje tutaj.
- **Że zobowiązanie z końca partii to to samo, które było na jej początku.** Częściowo sprawdza to
  teraz przeglądarka: zapamiętuje pierwsze zobowiązanie, jakie zobaczy przy danym stoliku, a
  późniejsze i inne zgłasza jako usterkę, zamiast je przyjąć. To sprawdzenie jest jednak węższe,
  niż brzmi, i warto wiedzieć, gdzie się kończy:
  - zapamiętane zostaje **pierwsze, jakie zobaczyła ta przeglądarka**, a nie to z początku partii —
    kto usiadł przy dwudziestym ruchu, ten zapamięta zobowiązanie z dwudziestego ruchu;
  - leży ono **w pamięci tej przeglądarki**: wyczyszczenie danych strony, wylogowanie albo otwarcie
    podsumowania na innym urządzeniu nie zostawia nic do porównania, i ekran zachowuje się wtedy
    tak jak wcześniej.

  Dlatego **własna kopia nadal jest jedyną rzeczą, która pokrywa resztę** — i dlatego aplikacja
  prosi, żeby ją zrobić.
- **Że serwer nie próbował wielu sekretów, zanim ogłosił zobowiązanie.** Chroni przed tym kolejność:
  sekret serwera powstaje przy zakładaniu stolika, zanim dotrze pierwsze ziarno gracza, więc serwer
  musiałby zgadnąć bajty, których jeszcze nie ma. Ale **to kolejność w kodzie, a nie coś widocznego
  w skrócie** — a kod jest w prywatnym repozytorium.
- **Że w materiale są Twoje własne 16 bajtów.** Są, ale przeglądarka ich nie zapamiętuje, więc na
  razie nie ma czym tego potwierdzić.

Wolimy to napisać, niż obiecywać więcej, niż ten mechanizm daje.

## Algorytmy

Wszystko powyżej to standardowe, publicznie opisane rzeczy — nic własnego:

- **Zobowiązanie bitowe** — [Wikipedia](https://pl.wikipedia.org/wiki/Zobowi%C4%85zanie_bitowe)
- **SHA-256** — [Wikipedia](https://pl.wikipedia.org/wiki/SHA-2)
- **HKDF**, rozciąganie materiału na ziarno generatora —
  [Wikipedia](https://en.wikipedia.org/wiki/HKDF) (po angielsku),
  [RFC 5869](https://datatracker.ietf.org/doc/html/rfc5869)
- **ChaCha** — [Wikipedia](https://en.wikipedia.org/wiki/Salsa20) (po angielsku),
  [RFC 8439](https://datatracker.ietf.org/doc/html/rfc8439); używamy wariantu ChaCha8 z biblioteki
  standardowej Go — [opis](https://go.dev/blog/chacha8rand) (po angielsku)
- **Tasowanie Fishera–Yatesa** —
  [Wikipedia](https://en.wikipedia.org/wiki/Fisher%E2%80%93Yates_shuffle) (po angielsku)

---

⬅️ [Strona główna](Home) · 📖 [Zasady gry](Zasady)
