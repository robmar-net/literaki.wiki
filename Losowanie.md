# Jak losujemy płytki

Płytki nie są dobierane „w trakcie". **Całe rozdanie jest przesądzone, zanim padnie pierwsza
płytka**, a serwer ogłasza to publicznie, zanim zobaczy jakikolwiek ruch. Po partii pokazuje liczby,
z których je policzył — i wtedy każdy może sprawdzić, że po drodze niczego nie podmienił.

Ta strona mówi dokładnie, skąd bierze się losowość, jakim wzorem liczone jest rozdanie i jak
sprawdzić partię samemu.

## Co widać w grze

**W trakcie partii**, na karcie stolika, jest **„Zobowiązanie do tego rozdania"** — 64 znaki.
To skrót [SHA-256](https://pl.wikipedia.org/wiki/SHA-2) liczb, z których wyszło rozdanie. Serwer
opublikował go, **zanim rozdał choć jedną płytkę**. Skopiuj go, jeśli chcesz sprawdzać: to jedyna
kopia, która jest naprawdę Twoja.

**Po partii**, na ekranie wyniku, jest **„Dowód, że rozdanie ustalono, zanim je rozdano"**. Serwer
ujawnia tam **materiał** — wyjściowe liczby — a **Twoja przeglądarka sama** liczy z niego SHA-256 i
porównuje z zobowiązaniem. Napis „Zgadza się" jest odpowiedzią przeglądarki, a nie naszą
deklaracją.

To jest [zobowiązanie bitowe](https://pl.wikipedia.org/wiki/Zobowi%C4%85zanie_bitowe): zamknięta
koperta, ogłoszona przed rozdaniem i otwarta po nim.

## Skąd bierze się losowość

Trzy składniki, i **żaden z nich nie należy do jednej strony**:

| składnik | ile | skąd |
|---|---|---|
| sekret serwera | 32 bajty | systemowy generator kryptograficzny, losowany **przy zakładaniu stolika** — zanim dotrze pierwsze ziarno gracza |
| ziarno gracza | po 16 bajtów **z każdego miejsca** | Twoja przeglądarka, [`crypto.getRandomValues`](https://developer.mozilla.org/pl/docs/Web/API/Crypto/getRandomValues), świeże za każdym razem, gdy siadasz |
| identyfikator stolika | 16 bajtów | UUID stolika |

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

Przy wymianie **najpierw dobierasz, a dopiero potem oddane płytki wracają na koniec worka** — więc
nie da się dobrać z powrotem tej, którą się właśnie oddało.

**Nic poza materiałem do tego nie wchodzi.** Ani zegar, ani adres, ani kolejność kliknięć — te same
bajty dają dokładnie tę samą sekwencję płytek, płytka w płytkę.

## Jak sprawdzić partię samemu

Przeglądarka liczy to za Ciebie, ale nie musisz jej wierzyć:

1. **W trakcie partii** skopiuj zobowiązanie z karty stolika (64 znaki).
2. **Po partii** skopiuj „Materiał, ujawniony na koniec".
3. Policz skrót u siebie — w terminalu (macOS albo Linux):

```
echo -n MATERIAŁ | xxd -r -p | shasum -a 256
```

Wynik musi być identyczny z zobowiązaniem z punktu 1. Jeśli jest — rozdania nie dało się dobrać pod
wynik, bo było przesądzone, zanim ktokolwiek zobaczył choćby jedną płytkę.

## Czego to **nie** dowodzi

Lepiej wiedzieć, gdzie ten dowód się kończy:

- **Że zobowiązanie z końca partii to to samo, które było na jej początku.** Nie sprawdza tego
  nic poza Twoją własną kopią — i dlatego aplikacja prosi, żeby ją zrobić.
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
