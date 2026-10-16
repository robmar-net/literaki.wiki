# Licences and attribution

*One page, in English, for all four languages. Licence terms translated four times are four texts
that can disagree, and none of the four word-list licences is mine to reword. The full texts are
`LICENSE` and `NOTICE` in the source repository — which is private — and those govern; this is a
summary that discharges the attribution the licences require.*

## The word lists

The words this game is played with are **not mine**. Six lists, each under its own licence, none of
them covered by the licence of the game — four from third parties, and two built by a project of
ours from third-party sources.

### polski — SJP.pl

- **Source:** <https://sjp.pl/sl/growy/>, list version `20260820`, 3 240 471 entries
- **Licence:** offered as GPL 2 **or**, at the recipient's option, **Creative Commons Attribution
  4.0 International** — <https://creativecommons.org/licenses/by/4.0/>. This project relies on CC BY 4.0.
- **Attribution:** *"Słownik języka polskiego"* word list, © sjp.pl contributors, licensed under
  CC BY 4.0.
- **Used exactly as published.** No entry added, removed or rewritten.
- ⚠️ **The word *meanings* the game shows are not this list and not CC BY 4.0** — see below.

### polski — STANDARD and BROAD

Two independent Polish lists, built by our own subproject
[literaki-slownik](https://github.com/robmar-net/literaki-slownik) rather than taken from a
dictionary site. **How they were built, and the criteria every word was judged against, is written
up on that project's own wiki: <https://github.com/robmar-net/literaki-slownik/wiki>** — including
what was deliberately left out and why.

- **Source:** release `v29`, built 2026-10-11. `LL-PL-STANDARD` 3 090 194 entries, `LL-PL-BROAD`
  3 479 364 entries. STANDARD is BROAD without archaic forms, following 2026 spelling.
- **Built from:** SGJP, *Słownik gramatyczny języka polskiego* (text export of 2026-08-23), under
  BSD-2-Clause; and KWJP, under **Creative Commons Attribution 4.0 International** —
  <https://creativecommons.org/licenses/by/4.0/>.
- **Licence:** the more demanding of the two sources governs what we must do. CC BY 4.0 requires
  attribution, and the permissive source does not relieve us of it. The subproject's own code is
  BSD-2-Clause and its own documentation CC BY 4.0; neither grants rights over the source material.
- **Attribution:** word lists built by the literaki-slownik project from SGJP (Zygmunt Saloni,
  Marcin Woliński, Robert Wołosz, Witold Gruszczyński, Danuta Skowrońska, Zbigniew Bronk) and from
  KWJP. Full provenance, the operations applied and the known limitations travel with the release as
  `ATTRIBUTIONS.md` and `LIMITATIONS.md`.
- **Two independent builds produced identical files** (`readiness: VERIFIED`), and the build refuses
  to write an artefact unless every word of the source list is found in the result.
- ⚠️ **The word *meanings* the game shows come from sjp.pl whichever list you play on** — see below.
  A word these lists accept and sjp.pl has no entry for is shown with no explanation, which is a
  fact about the explanation source and not about whether the word was legal.

### english — ENABLE1

- **Source:** ENABLE (Enhanced North American Benchmark LExicon), by Alan Beale and M. Cooper —
  <https://github.com/dolph/dictionary>. Frozen since the 1990s; retrieved 2026-09-03. 172 823 entries.
- **Licence:** **public domain.** Released by its author for anyone to use or distribute in any
  manner they see fit, with no fee and no registration.
- **Attribution:** not required. Named here because a list nobody can name is a list nobody can check.
- **Used exactly as published.**

### español — RLA-ES

- **Source:** the free Spanish dictionaries of Santiago Bosio — <https://github.com/sbosio/rla-es>,
  release v2.9. Playing list: 924 792 entries.
- **Licence:** GPL v3+ **or** **LGPL v3 or later** **or** MPL 1.1, at the recipient's option —
  <https://www.gnu.org/licenses/lgpl-3.0.en.html>. This project relies on the LGPL v3+.
- **Attribution:** Spanish dictionaries by the RLA-ES project, © Santiago Bosio and contributors.
- ⚠️ **Modified — see below.**

### українська — spell-uk

- **Source:** the Ukrainian ispell/aspell dictionaries of Andriy Rysin and contributors —
  <https://github.com/arysin/spell-uk>, version 1.9.6. Playing list: 1 673 207 entries.
- **Licence:** GPL **or**, at the recipient's option, **LGPL version 2 or any later version** —
  <https://www.gnu.org/licenses/old-licenses/lgpl-2.1.en.html>. This project relies on the LGPL v2+.
- **Attribution:** Ukrainian spelling dictionary, © 1999–2015 Vladimir Yakovchuk, Oleg Podgurniy,
  Dmytro Kovalyov, Maksym Polyakov, Andriy Rysin, Valentyn Solomko, Volodymyr M. Lisivka and
  Eugeniy Meshcheryakov.
- ⚠️ **Modified — see below.**

## Modifications

The Spanish and Ukrainian lists **were changed**, and saying so is what their licences require.

Both are hunspell spelling dictionaries rather than word lists, so the first step changes no content
at all: `unmunch` expands the stems and affix rules into the forms they describe. Then:

**Spanish**, 1 298 509 expanded forms → 924 792:

- entries not entirely lower case dropped (14 198) — proper nouns and acronyms, which a tile game
  does not play;
- **stress accents removed** — á é í ó ú ü become a e i o u, while ñ is a letter of the alphabet and
  stays. Spanish crossword play disregards accents, and no accented letter has a tile. This merged
  359 490 forms into ones already present;
- 20 entries carrying a character outside the alphabet, and 9 shorter than two letters, dropped.

**Ukrainian**, 1 910 854 expanded forms → 1 673 207:

- entries not entirely lower case dropped (177 369);
- **hyphenated forms dropped** (45 105) — a hyphen has no tile and cannot be laid on a board;
- **the apostrophe U+0027 normalised to U+02BC** (23 087 forms). U+02BC is what Ukrainian
  orthography calls for and is a Unicode *letter*, so it can carry a code; the typewriter apostrophe
  is punctuation and the pack refuses it. Those words stay in the dictionary and cannot be played,
  because the apostrophe has no tile;
- 19 entries shorter than two letters dropped.

**Neither transformation adds a word.** Every surviving entry of every list is present in the
lexicon built from it, which the build verifies before it writes anything. The `.dawg` files shipped
with the game are a lossless re-encoding for fast lookup: the set of words each accepts is identical
to the list it came from.

### One list deliberately not used

`dict_uk` supersedes spell-uk upstream, and publishes its **data under CC BY-NC-SA 4.0**. The
NonCommercial term would attach to every future use of this game, so the older list was chosen on
purpose and the cost — older data — is accepted.

## The word meanings from sjp.pl

The Polish explanations the game shows for a held tile are **not part of the CC BY 4.0 word list**
and carry no licence of their own: they belong to sjp.pl's contributors, are shown with the
permission of the **SJP.PL team** (2026-09-23), are never copied or redistributed, and are credited
exactly as the team asked — by the link *sjp.pl/SŁOWO* alone, with no author and no date.

## The word meanings from Wiktionary

The English, Spanish and Ukrainian explanations come from **en.wiktionary.org**,
**es.wiktionary.org** and **uk.wiktionary.org**. They are **not part of any word list** — no wiki
decides whether a word may be played — and they are used under **CC BY-SA 4.0**, the one licence
here with a share-alike term. Each is fetched while you play and never stored, and each is shown
shortened: its wiki is named beside it, the licence is linked, and so is the entry itself, from
which the list of everyone who wrote it is one click away. Nobody at Wikimedia endorses this game.

<a id="photos"></a>

## The table photographs

A table outside the Salons can be shown with a photograph. There are **212** of them, all from
[Wikimedia Commons](https://commons.wikimedia.org/), by **151** photographers: **120** under
**Creative Commons Attribution 4.0 International** (<https://creativecommons.org/licenses/by/4.0/>) and **92**
dedicated to the public domain under **CC0 1.0** (<https://creativecommons.org/publicdomain/zero/1.0/>).
None of them is covered by the licence of the game.

- **Attribution:** every photograph is credited below — its name in the game, its author, its page on
  Commons and its licence. CC0 does not require this; they are credited anyway, the same way.
- **Modified — every one of them.** Each was cropped to a square, scaled down to 1024 × 1024 and
  256 × 256 pixels, converted to sRGB and saved as WebP with its metadata removed. Nothing was
  painted over, combined or added.
- **Release:** `full-v1` of our photo catalogue, chosen by hand after its licence was checked
  automatically: a photograph whose page asks for a credit text of its own, carries a deletion or
  copyright-dispute notice, or names restrictions beyond its licence was not taken.
- No photographer endorses this game.

### Cities

| Photo | Author | Source | Licence |
|---|---|---|---|
| Cobh | Podstawko | [Clock Tower in Cobh.jpg](https://commons.wikimedia.org/wiki/File:Clock_Tower_in_Cobh.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Dinan | Mario Falcetti | [Francia - Dinan Tour de l'Horloge.jpg](https://commons.wikimedia.org/wiki/File:Francia_-_Dinan_Tour_de_l%27Horloge.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Korčula | Quintin Soloviev | [Korčula Old Town, Croatia (2024).jpg](https://commons.wikimedia.org/wiki/File:Kor%C4%8Dula_Old_Town,_Croatia_%282024%29.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Marina walencka | Mukeber | [Valencia Skyline.jpg](https://commons.wikimedia.org/wiki/File:Valencia_Skyline.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Meczet Janczarów | Jebulon | [Former mosque harbour Chania evening sun.jpg](https://commons.wikimedia.org/wiki/File:Former_mosque_harbour_Chania_evening_sun.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Okolice Lure | A.BourgeoisP | [2025-06 - Lure - 03.jpg](https://commons.wikimedia.org/wiki/File:2025-06_-_Lure_-_03.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Port Retimno | Jebulon | [Harbour snowy mountains Rethymno Crete Greece.jpg](https://commons.wikimedia.org/wiki/File:Harbour_snowy_mountains_Rethymno_Crete_Greece.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Quebec wieczorem | Wilfredor | [Quebec City skyline at sunset 3.jpg](https://commons.wikimedia.org/wiki/File:Quebec_City_skyline_at_sunset_3.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Rio wieczorem | Wilfredor | [Rio de Janeiro skyline and Sugarloaf Mountain at sunset, Brazil 3.jpg](https://commons.wikimedia.org/wiki/File:Rio_de_Janeiro_skyline_and_Sugarloaf_Mountain_at_sunset,_Brazil_3.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Rynek gniewski | Monika Towiańska | [Gniew Stare Miasto.jpg](https://commons.wikimedia.org/wiki/File:Gniew_Stare_Miasto.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Wawel zimą | Аимаина хикари | [Wawel 04.jpg](https://commons.wikimedia.org/wiki/File:Wawel_04.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Wieżowce Wiednia | Marte007 | [Wienerberg City Skyline.jpg](https://commons.wikimedia.org/wiki/File:Wienerberg_City_Skyline.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |

### Mountains

| Photo | Author | Source | Licence |
|---|---|---|---|
| Andy chilijskie | Sarah Stierch | [Andes Mountains - Chile - Sarah Stierch.jpg](https://commons.wikimedia.org/wiki/File:Andes_Mountains_-_Chile_-_Sarah_Stierch.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Andy peruwiańskie | Janusz Plewniak | [Janusz Plewniak PERU Andy o swicie 4910 m npm luty 2017.jpg](https://commons.wikimedia.org/wiki/File:Janusz_Plewniak_PERU_Andy_o_swicie_4910_m_npm_luty_2017.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Andy wieczorem | Sarah Stierch | [Chile - Andes - Sunset - Stierch.jpg](https://commons.wikimedia.org/wiki/File:Chile_-_Andes_-_Sunset_-_Stierch.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Cima Loverdina | Orsodelbrenta | [Cima Loverrdina 3.jpg](https://commons.wikimedia.org/wiki/File:Cima_Loverrdina_3.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Civetta | Dmitry Djouce | [Civetta - Dolomites, Italy - 2025.jpg](https://commons.wikimedia.org/wiki/File:Civetta_-_Dolomites,_Italy_-_2025.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Czerwone urwiska | Ruditaly | [Vista de la Serranía de los Volcanes - Codo de los Andes, Bolivia.png](https://commons.wikimedia.org/wiki/File:Vista_de_la_Serran%C3%ADa_de_los_Volcanes_-_Codo_de_los_Andes,_Bolivia.png) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Dolomity Sekstyńskie | Tomzawa | [Croda dei Toni 2024.07 1.jpg](https://commons.wikimedia.org/wiki/File:Croda_dei_Toni_2024.07_1.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Fitz Roy | Raven Winters | [Fitz Roy from the road.jpg](https://commons.wikimedia.org/wiki/File:Fitz_Roy_from_the_road.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Gorczański szlak | Jakub Hałun | [Szlak na Turbacz w Gorcach, 20241019 0939 6135.jpg](https://commons.wikimedia.org/wiki/File:Szlak_na_Turbacz_w_Gorcach,_20241019_0939_6135.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Jastrzębia Turnia | Roliwa | [Jastrzębia Turnia.jpg](https://commons.wikimedia.org/wiki/File:Jastrz%C4%99bia_Turnia.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Kolumbijskie pasma | Biodiego88 | [Espalda del Nevado.jpg](https://commons.wikimedia.org/wiki/File:Espalda_del_Nevado.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Koprowa Przełęcz | Aawiosnaa | [Koprowa Przełęcz.jpg](https://commons.wikimedia.org/wiki/File:Koprowa_Prze%C5%82%C4%99cz.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| La Palma | HLI-Photography | [Landscape near Las Manchas (53511227664).jpg](https://commons.wikimedia.org/wiki/File:Landscape_near_Las_Manchas_%2853511227664%29.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Lodowiec Juncal | Angellogonz | [Milky way over Glaciar Juncal - Los Andes, Chile.jpg](https://commons.wikimedia.org/wiki/File:Milky_way_over_Glaciar_Juncal_-_Los_Andes,_Chile.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Marmolada | Dmitry Djouce | [Marmolada - Dolomites, Italy - 2025.jpg](https://commons.wikimedia.org/wiki/File:Marmolada_-_Dolomites,_Italy_-_2025.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Matterhorn | Paasikivi | [Matterhorn (87794).jpg](https://commons.wikimedia.org/wiki/File:Matterhorn_%2887794%29.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Monte Bedole | Orsodelbrenta | [Monte Bedole.jpg](https://commons.wikimedia.org/wiki/File:Monte_Bedole.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Monte Corona | Orsodelbrenta | [Monte Corona da nord.jpg](https://commons.wikimedia.org/wiki/File:Monte_Corona_da_nord.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Panorama Tatr | Jakub Hałun | [Widok na Tatry z wieży widokowej na Radziejowej, 20240407 1150 7231.jpg](https://commons.wikimedia.org/wiki/File:Widok_na_Tatry_z_wie%C5%BCy_widokowej_na_Radziejowej,_20240407_1150_7231.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Pochmurne Dolomity | Dmitry Djouce | [Near Forcella Venegiotta - Dolomites, Italy - 2025.jpg](https://commons.wikimedia.org/wiki/File:Near_Forcella_Venegiotta_-_Dolomites,_Italy_-_2025.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Seceda | BobTanGo | [The Dolomites from Seceda.jpg](https://commons.wikimedia.org/wiki/File:The_Dolomites_from_Seceda.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Tatry Bielskie | Eligiusz Jakimowicz | [Dolina Zadnich Koperszadów i po prawej Murań (1890 m n.p.m.).jpg](https://commons.wikimedia.org/wiki/File:Dolina_Zadnich_Koperszad%C3%B3w_i_po_prawej_Mura%C5%84_%281890_m_n.p.m.%29.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Tatrzańskie granie | Aawiosnaa | [Mały Kozi Wierch.jpg](https://commons.wikimedia.org/wiki/File:Ma%C5%82y_Kozi_Wierch.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Vette Feltrine | Dmitry Djouce | [Near Rifugio Dal Piaz - Dolomites, Italy - 2025.jpg](https://commons.wikimedia.org/wiki/File:Near_Rifugio_Dal_Piaz_-_Dolomites,_Italy_-_2025.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Wielki Chocz | Cunikm | [View of Tatras from Choc.jpg](https://commons.wikimedia.org/wiki/File:View_of_Tatras_from_Choc.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Zimowe Tatry | AS Photography from Poland | [Winter panorama of the Tatra Mountains - 2026.jpg](https://commons.wikimedia.org/wiki/File:Winter_panorama_of_the_Tatra_Mountains_-_2026.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |

### Lakes

| Photo | Author | Source | Licence |
|---|---|---|---|
| Czarny Staw | Drejwen | [Czarny Staw Gąsienicowy 29.07.2026.jpg](https://commons.wikimedia.org/wiki/File:Czarny_Staw_G%C4%85sienicowy_29.07.2026.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Górskie jezioro | AS Photography from Poland | [Mountain lake and a clear blue sky (54844909972).jpg](https://commons.wikimedia.org/wiki/File:Mountain_lake_and_a_clear_blue_sky_%2854844909972%29.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Jesienne liście | Iurie Nistor | [Autumn leaves on the water, Lake Nr1 of Dumitru Rascanu Park.jpg](https://commons.wikimedia.org/wiki/File:Autumn_leaves_on_the_water,_Lake_Nr1_of_Dumitru_Rascanu_Park.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Jeziorko Fløyen | Acediscovery | [Lake-Fløyen-April-2011.jpg](https://commons.wikimedia.org/wiki/File:Lake-Fl%C3%B8yen-April-2011.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Jezioro Bled | Dreamy Pixel | [Autumn panorama at lake Bled from Ojstrica.jpg](https://commons.wikimedia.org/wiki/File:Autumn_panorama_at_lake_Bled_from_Ojstrica.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Jezioro Czchowskie | Jakub Hałun | [Tropsztyn Castle overlooking Czchów Lake, Wytrzyszczka, Lesser Poland Voivodeship, 20251025 0803 5046.jpg](https://commons.wikimedia.org/wiki/File:Tropsztyn_Castle_overlooking_Czch%C3%B3w_Lake,_Wytrzyszczka,_Lesser_Poland_Voivodeship,_20251025_0803_5046.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Jezioro Czorsztyńskie | Jakub Hałun | [Niedzica Dam, view from the Niedzica Castle, 20260228 1335 9726.jpg](https://commons.wikimedia.org/wiki/File:Niedzica_Dam,_view_from_the_Niedzica_Castle,_20260228_1335_9726.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Jezioro Krasne | Grzegorz W. Tężycki | [Krasne Lake ~22nhtzbi.jpg](https://commons.wikimedia.org/wiki/File:Krasne_Lake_~22nhtzbi.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Jezioro McKay | Dwong33 | [McKay Lake (Ottawa) in Autumn.jpg](https://commons.wikimedia.org/wiki/File:McKay_Lake_%28Ottawa%29_in_Autumn.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Jezioro Ross | Extemporalist | [Autumn View from Ross Lake Provincial Park.jpg](https://commons.wikimedia.org/wiki/File:Autumn_View_from_Ross_Lake_Provincial_Park.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Jezioro Weiming | 星外之神 | [Autumn in Peking University's Weiming Lake Island.jpg](https://commons.wikimedia.org/wiki/File:Autumn_in_Peking_University%27s_Weiming_Lake_Island.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Jezioro Zegrzyńskie | Dereckson | [North bank of Zegrze lake, Serock, September 2019 (ii).jpg](https://commons.wikimedia.org/wiki/File:North_bank_of_Zegrze_lake,_Serock,_September_2019_%28ii%29.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Oczko polodowcowe | Jeż0216 | [Postglacial lake of Puck, Poland.jpg](https://commons.wikimedia.org/wiki/File:Postglacial_lake_of_Puck,_Poland.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Painshill Park | AndyScott | [Painshill Park, view along the lake in autumn towards the Abbey.jpg](https://commons.wikimedia.org/wiki/File:Painshill_Park,_view_along_the_lake_in_autumn_towards_the_Abbey.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Starorzecze | Jakub Hałun | [Starorzecze w Stokach Starych, województwo świętokrzyskie, 20240629 1305 0343.jpg](https://commons.wikimedia.org/wiki/File:Starorzecze_w_Stokach_Starych,_wojew%C3%B3dztwo_%C5%9Bwi%C4%99tokrzyskie,_20240629_1305_0343.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Złote jezioro | Trougnouf | [Isaac Lake during golden hour, moments before a storm (DSCF2631).jpg](https://commons.wikimedia.org/wiki/File:Isaac_Lake_during_golden_hour,_moments_before_a_storm_%28DSCF2631%29.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Złote liście | Dreamy Pixel | [Autumn leaves floating in lake Bled 2014.jpg](https://commons.wikimedia.org/wiki/File:Autumn_leaves_floating_in_lake_Bled_2014.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |

### Sea and coasts

| Photo | Author | Source | Licence |
|---|---|---|---|
| Bałtyk | DmitroCzegovets | [Baltic Sea from Kolobrzeg.jpg](https://commons.wikimedia.org/wiki/File:Baltic_Sea_from_Kolobrzeg.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Eskifjörður | Jakub Hałun | [Eskifjörður fjord, Fjarðabyggð municipality, Iceland, 20240717 1826 1877.jpg](https://commons.wikimedia.org/wiki/File:Eskifj%C3%B6r%C3%B0ur_fjord,_Fjar%C3%B0abygg%C3%B0_municipality,_Iceland,_20240717_1826_1877.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Fala wieczorem | Christian Ferrer | [Sunset on the Aresquiers beach.jpg](https://commons.wikimedia.org/wiki/File:Sunset_on_the_Aresquiers_beach.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Fiord Innvik | Junior | [Innvik Utvik Hildaneset.jpg](https://commons.wikimedia.org/wiki/File:Innvik_Utvik_Hildaneset.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Kamienny falochron | Christian Ferrer | [Dike in Frontignan.jpg](https://commons.wikimedia.org/wiki/File:Dike_in_Frontignan.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Nadmorska grota | Wilfredor | [Gruta da sacristia, Maricá, Rio de Janeiro, Brazil.jpg](https://commons.wikimedia.org/wiki/File:Gruta_da_sacristia,_Maric%C3%A1,_Rio_de_Janeiro,_Brazil.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Plaża Billudden | Lukas Beck | [Naturschutzgebiet Billudden lub 2025-07-14 img06.jpg](https://commons.wikimedia.org/wiki/File:Naturschutzgebiet_Billudden_lub_2025-07-14_img06.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Plaża Rialto | Lianguanlun | [Sea stacks off Rialto Beach Olympic National Park.jpg](https://commons.wikimedia.org/wiki/File:Sea_stacks_off_Rialto_Beach_Olympic_National_Park.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Przystań fiordowa | Sawih1635 | [Scenic View of Norwegian Fjord Harbor.jpg](https://commons.wikimedia.org/wiki/File:Scenic_View_of_Norwegian_Fjord_Harbor.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Reynisdrangar | Redido964 | [Reynisdrangar Sea Stacks at Reynisfjara Beach.jpg](https://commons.wikimedia.org/wiki/File:Reynisdrangar_Sea_Stacks_at_Reynisfjara_Beach.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Rozmyte fale | Christian Ferrer | [Waves at La Corniche.jpg](https://commons.wikimedia.org/wiki/File:Waves_at_La_Corniche.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Skalne iglice | Dexter Perkins | [Sea stacks (GeoDIL number - 3132).jpg](https://commons.wikimedia.org/wiki/File:Sea_stacks_%28GeoDIL_number_-_3132%29.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Skały Lüshun | Lianguanlun | [Monkey-shaped sea stack near Lushun Dalian Liaoning.jpg](https://commons.wikimedia.org/wiki/File:Monkey-shaped_sea_stack_near_Lushun_Dalian_Liaoning.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Skuty fiord | W.carter | [Ice on Gullmarn fjord at Holma boat club 1.jpg](https://commons.wikimedia.org/wiki/File:Ice_on_Gullmarn_fjord_at_Holma_boat_club_1.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Sztorm bałtycki | Socket0 | [Stormy Baltic sea on Bornholm.jpg](https://commons.wikimedia.org/wiki/File:Stormy_Baltic_sea_on_Bornholm.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Turkusowa zatoka | Serhio Magpie | [Sea Cliff 2.jpg](https://commons.wikimedia.org/wiki/File:Sea_Cliff_2.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Valahnúkamöl | Joe deSousa | [Sea Stack, Valahnúkamöl, Iceland (45192596435).jpg](https://commons.wikimedia.org/wiki/File:Sea_Stack,_Valahn%C3%BAkam%C3%B6l,_Iceland_%2845192596435%29.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Wybrzeże Tasmanii | Gary Houston | [Coast at Bicheno Tasmania 20190725-017.jpg](https://commons.wikimedia.org/wiki/File:Coast_at_Bicheno_Tasmania_20190725-017.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Zatoka Hevenor | Extemporalist | [Looking westward down Hevenor Inlet.webp](https://commons.wikimedia.org/wiki/File:Looking_westward_down_Hevenor_Inlet.webp) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Zielona skałka | Acediscovery | [Corfu-Sea-Stack.jpg](https://commons.wikimedia.org/wiki/File:Corfu-Sea-Stack.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Łotewska plaża | YMV1969 | [Coast in Saunags.jpg](https://commons.wikimedia.org/wiki/File:Coast_in_Saunags.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |

### Forests

| Photo | Author | Source | Licence |
|---|---|---|---|
| Diabelska Wieża | DimiTalen | [Grassland and pine forest along Red Beds Trail, Devils Tower National Monument, 2009.jpg](https://commons.wikimedia.org/wiki/File:Grassland_and_pine_forest_along_Red_Beds_Trail,_Devils_Tower_National_Monument,_2009.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Dolina Hautefort | Jebulon | [Landscape château Hautefort 32.jpg](https://commons.wikimedia.org/wiki/File:Landscape_ch%C3%A2teau_Hautefort_32.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Glenariff | Giorgio Galeotti | [Stream - Glenariff Forest, Ballymena , Northern Ireland, UK - August 15, 2017.jpg](https://commons.wikimedia.org/wiki/File:Stream_-_Glenariff_Forest,_Ballymena_,_Northern_Ireland,_UK_-_August_15,_2017.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Grecki potok | Jebulon | [Undergrowth and stream Drymona Euboea Greece.jpg](https://commons.wikimedia.org/wiki/File:Undergrowth_and_stream_Drymona_Euboea_Greece.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Himalajski las | Pinakpani | [Rishop Pine forest at 6 mile, Rishop 10.jpg](https://commons.wikimedia.org/wiki/File:Rishop_Pine_forest_at_6_mile,_Rishop_10.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Las Daintree | Killerscene | [Daintree Rainforest 2.jpg](https://commons.wikimedia.org/wiki/File:Daintree_Rainforest_2.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Las Karura | Brihaspati | [Stream of water at Karura Forest.jpg](https://commons.wikimedia.org/wiki/File:Stream_of_water_at_Karura_Forest.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Las sosnowo-brzozowy | Totila123 | [Pine and Birch Forest in Autumn, Szczecin.jpg](https://commons.wikimedia.org/wiki/File:Pine_and_Birch_Forest_in_Autumn,_Szczecin.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Las Tiadaghton | Nicholas\_T | [Mountain Stream (Tiadaghton State Forest).jpg](https://commons.wikimedia.org/wiki/File:Mountain_Stream_%28Tiadaghton_State_Forest%29.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Leśna mgła | Mar Mkrtchyan | [Foggy forest hillside.jpg](https://commons.wikimedia.org/wiki/File:Foggy_forest_hillside.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Leśne promienie | Ted Moravec | [Light rays in a foggy forest (55092954957).jpg](https://commons.wikimedia.org/wiki/File:Light_rays_in_a_foggy_forest_%2855092954957%29.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Mglisty Dilidżan | Mar Mkrtchyan | [Misty forest landscape in Dilijan.jpg](https://commons.wikimedia.org/wiki/File:Misty_forest_landscape_in_Dilijan.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Mglisty las | Dreamy Pixel | [Smolnik foggy forest road.jpg](https://commons.wikimedia.org/wiki/File:Smolnik_foggy_forest_road.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Młody buk | W.carter | [Young beech in spruce forest.jpg](https://commons.wikimedia.org/wiki/File:Young_beech_in_spruce_forest.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Potok Tsumago | DimiTalen | [Forest stream, Tsumago-juku, Nagiso, 2016.jpg](https://commons.wikimedia.org/wiki/File:Forest_stream,_Tsumago-juku,_Nagiso,_2016.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Puszcza Białowieska | Bouke ten Cate | [Bialowieza strikte reservaat - Bielowieza strict reserve - daslook - ramsons - Allium ursinum.jpg](https://commons.wikimedia.org/wiki/File:Bialowieza_strikte_reservaat_-_Bielowieza_strict_reserve_-_daslook_-_ramsons_-_Allium_ursinum.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Sosny długowieczne | Z3lvs | [Ancient Bristlecone Pine Forest 04 30 2022 1.jpg](https://commons.wikimedia.org/wiki/File:Ancient_Bristlecone_Pine_Forest_04_30_2022_1.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Strumień tropikalny | Dinosauradoodles | [Rainforest inventory site Sonrisal.jpg](https://commons.wikimedia.org/wiki/File:Rainforest_inventory_site_Sonrisal.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Szumiący potok | Wendelin Jacober from Luzern, Schweiz | [Forest stream - Flickr - Wendelin Jacober.jpg](https://commons.wikimedia.org/wiki/File:Forest_stream_-_Flickr_-_Wendelin_Jacober.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Tropikalne palmy | ImagePerson | [Palms and Rainforest St Lucia 0104.jpg](https://commons.wikimedia.org/wiki/File:Palms_and_Rainforest_St_Lucia_0104.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Wyspa Kaien | Extemporalist | [Stream cascades over bedrock on Kaien Island, British Columbia, Canada.png](https://commons.wikimedia.org/wiki/File:Stream_cascades_over_bedrock_on_Kaien_Island,_British_Columbia,_Canada.png) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |

### Deserts and dunes

| Photo | Author | Source | Licence |
|---|---|---|---|
| Gobi wieczorem | Orgio89 | [Mongolian Gobi desert dune 1121.jpg](https://commons.wikimedia.org/wiki/File:Mongolian_Gobi_desert_dune_1121.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Koryto Borrego | Z3lvs | [Borrego Palm Canyon - Seasonal Wash.jpg](https://commons.wikimedia.org/wiki/File:Borrego_Palm_Canyon_-_Seasonal_Wash.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Ksar marokański | Pedu0303 | [Sahara - Maroc - Marrocos - Morrocco - 2019 2.jpg](https://commons.wikimedia.org/wiki/File:Sahara_-_Maroc_-_Marrocos_-_Morrocco_-_2019_2.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Lakier pustynny | Surfsupusa at en.wikipedia | [Desert Varnish - Horseshoe Canyon.jpg](https://commons.wikimedia.org/wiki/File:Desert_Varnish_-_Horseshoe_Canyon.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Marokańska oaza | Pedu0303 | [Sahara - Maroc - Marrocos - Morrocco - 2019 54.jpg](https://commons.wikimedia.org/wiki/File:Sahara_-_Maroc_-_Marrocos_-_Morrocco_-_2019_54.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Pustynia Gobi | Orgio89 | [Mongolian Gobi desert dune 159.jpg](https://commons.wikimedia.org/wiki/File:Mongolian_Gobi_desert_dune_159.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Solnisko Bonneville | Mx. Granger | [Sunrise at the Bonneville Salt Flats 3.jpg](https://commons.wikimedia.org/wiki/File:Sunrise_at_the_Bonneville_Salt_Flats_3.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Uschłe drzewo | Freyire | [On the Sandune.jpg](https://commons.wikimedia.org/wiki/File:On_the_Sandune.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Wielki Kanion | Bernard Spragg. NZ from Christchurch, New Zealand | [Deep in The Grand Canyon. (41271451924).jpg](https://commons.wikimedia.org/wiki/File:Deep_in_The_Grand_Canyon._%2841271451924%29.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Wieża widokowa | Kram Eclod | [Desert Tower, Desert View, Grand Canyon.jpg](https://commons.wikimedia.org/wiki/File:Desert_Tower,_Desert_View,_Grand_Canyon.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Wydmy Kolorado | mark byzewski | [Great Sand Dunes, Colorado (55153955428).jpg](https://commons.wikimedia.org/wiki/File:Great_Sand_Dunes,_Colorado_%2855153955428%29.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Wydmy Namibu | Ralf Hüsges | [Namib (55128670680).jpg](https://commons.wikimedia.org/wiki/File:Namib_%2855128670680%29.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Wydmy Sahary | Sgroey | [Sahara ouarzazate.jpg](https://commons.wikimedia.org/wiki/File:Sahara_ouarzazate.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Źrebię pustynne | Mostafameraji | [Horses in Iran - Kavir National Park 14.jpg](https://commons.wikimedia.org/wiki/File:Horses_in_Iran_-_Kavir_National_Park_14.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |

### Gardens and flowers

| Photo | Author | Source | Licence |
|---|---|---|---|
| Biały kosmos | MOs810 | [Experimental flower meadow, MOPR Poznań, ul. Cześnikowska.jpg](https://commons.wikimedia.org/wiki/File:Experimental_flower_meadow,_MOPR_Pozna%C5%84,_ul._Cze%C5%9Bnikowska.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Czerwone tulipany | Alabama Extension | [Field of red tulips in bloom - 49745674823.jpg](https://commons.wikimedia.org/wiki/File:Field_of_red_tulips_in_bloom_-_49745674823.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Japoński staw | MSwierenga | [Japanese garden waterfall at Meijer Gardens.jpg](https://commons.wikimedia.org/wiki/File:Japanese_garden_waterfall_at_Meijer_Gardens.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Kamienna latarnia | Guywelch2000 | [Seattle Japanese Garden pond and lantern, 21 June 2026.jpg](https://commons.wikimedia.org/wiki/File:Seattle_Japanese_Garden_pond_and_lantern,_21_June_2026.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Karpie koi | Thesavagenorwegian | [Normandale Japanese Garden with Koi.jpg](https://commons.wikimedia.org/wiki/File:Normandale_Japanese_Garden_with_Koi.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Kłosy lawendy | www.slon.pics | [Blurry lavender field.jpg](https://commons.wikimedia.org/wiki/File:Blurry_lavender_field.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Maki polne | Gerda Arendt | [Poppies in barley field in wind, Eschenhahn.jpg](https://commons.wikimedia.org/wiki/File:Poppies_in_barley_field_in_wind,_Eschenhahn.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Morze lawendy | Robert Brink | [Lavender field in bloom.jpg](https://commons.wikimedia.org/wiki/File:Lavender_field_in_bloom.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Ogród Como | Ijk19 | [Como Park and Conservatory Japanese Garden.jpg](https://commons.wikimedia.org/wiki/File:Como_Park_and_Conservatory_Japanese_Garden.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Ogród japoński | Daderot | [Flat Garden - Portland Japanese Garden - Portland, Oregon - DSC08354.jpg](https://commons.wikimedia.org/wiki/File:Flat_Garden_-_Portland_Japanese_Garden_-_Portland,_Oregon_-_DSC08354.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Oranżeria Longwood | Afever | [Longwood Gardens conservatory in June 2022.jpg](https://commons.wikimedia.org/wiki/File:Longwood_Gardens_conservatory_in_June_2022.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Pole tulipanów | acediscovery | [Pink-Tulip-Fields Bollenstreek Hillegom.jpg](https://commons.wikimedia.org/wiki/File:Pink-Tulip-Fields_Bollenstreek_Hillegom.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Pąk maku | Michael Osgood | [Poppy and the Spider.jpg](https://commons.wikimedia.org/wiki/File:Poppy_and_the_Spider.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |

### Animals

| Photo | Author | Source | Licence |
|---|---|---|---|
| Chmara jeleni | Iwona Kałuzińska | [Jeleń szlachetny (Cervus elaphus) 3.jpg](https://commons.wikimedia.org/wiki/File:Jele%C5%84_szlachetny_%28Cervus_elaphus%29_3.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Jeleń | Photographic discoveries with Ray | [The Sovereign of Bedfords Park - Flickr - Photographic discoveries with Ray.jpg](https://commons.wikimedia.org/wiki/File:The_Sovereign_of_Bedfords_Park_-_Flickr_-_Photographic_discoveries_with_Ray.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Jeleń londyński | Julian Herzog (Website) | [Red Deer Cervus Elaphus Richmond Park 2025 01.jpg](https://commons.wikimedia.org/wiki/File:Red_Deer_Cervus_Elaphus_Richmond_Park_2025_01.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Jeleń szlachetny | Iwona Kałuzińska | [Jeleń szlachetny (Cervus elaphus) 2.jpg](https://commons.wikimedia.org/wiki/File:Jele%C5%84_szlachetny_%28Cervus_elaphus%29_2.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Kawka pasażerka | Julian Herzog (Website) | [Eurasian Jackdaw Atop a Red Deer Richmond Park 2025 01.jpg](https://commons.wikimedia.org/wiki/File:Eurasian_Jackdaw_Atop_a_Red_Deer_Richmond_Park_2025_01.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Kozica karpacka | Just In AR | [Capra neagră.jpg](https://commons.wikimedia.org/wiki/File:Capra_neagr%C4%83.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Kozica leśna | Miloslav Rejha | [Chřibský vrch, Česká Kamenice 2017-07 03.jpg](https://commons.wikimedia.org/wiki/File:Ch%C5%99ibsk%C3%BD_vrch,_%C4%8Cesk%C3%A1_Kamenice_2017-07_03.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Kozica włoska | Marie-Lan Taÿ Pamart | [Rupicapra rupicapra Gran Paradiso 20190909 t154923.jpg](https://commons.wikimedia.org/wiki/File:Rupicapra_rupicapra_Gran_Paradiso_20190909_t154923.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Leżący jeleń | VmeganV | [Red deer, Poland.jpg](https://commons.wikimedia.org/wiki/File:Red_deer,_Poland.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Lis | Alexis Lours | [Red Fox drinking from a lake in Gennevilliers, France.jpg](https://commons.wikimedia.org/wiki/File:Red_Fox_drinking_from_a_lake_in_Gennevilliers,_France.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Lis brodzący | Alexis Lours | [Red Fox 2025 09 28 02.jpg](https://commons.wikimedia.org/wiki/File:Red_Fox_2025_09_28_02.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Lis rudy | Romzig | [Rotfuchs (Mai 2025) 2.jpg](https://commons.wikimedia.org/wiki/File:Rotfuchs_%28Mai_2025%29_2.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Niedźwiedź brunatny | Mrkoww | [Pacific Northwest Brown Bear 2.jpg](https://commons.wikimedia.org/wiki/File:Pacific_Northwest_Brown_Bear_2.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Para danieli | Julian Herzog (Website) | [Fallow Deer Dama Dama in Richmond Park 2023 03.jpg](https://commons.wikimedia.org/wiki/File:Fallow_Deer_Dama_Dama_in_Richmond_Park_2023_03.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Portret żubra | Joselodos | [Beautiful young European bison portrait.jpg](https://commons.wikimedia.org/wiki/File:Beautiful_young_European_bison_portrait.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Stado jeleni | Bj.schoenmakers | [Cervus elaphus (Red deer), Veluwe, the Netherlands.jpg](https://commons.wikimedia.org/wiki/File:Cervus_elaphus_%28Red_deer%29,_Veluwe,_the_Netherlands.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Słoń kenijski | Hobbyfotowiki | [African bush elephant (Loxodonta africana), Masai Mara.jpg](https://commons.wikimedia.org/wiki/File:African_bush_elephant_%28Loxodonta_africana%29,_Masai_Mara.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Żubr | Bouke ten Cate | [Wisent - European bison - Bison bonasus - Wiking.jpg](https://commons.wikimedia.org/wiki/File:Wisent_-_European_bison_-_Bison_bonasus_-_Wiking.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Żubry zimą | Byrdyak | [Три зубри.jpg](https://commons.wikimedia.org/wiki/File:%D0%A2%D1%80%D0%B8_%D0%B7%D1%83%D0%B1%D1%80%D0%B8.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |

### Birds

| Photo | Author | Source | Licence |
|---|---|---|---|
| Bocian biały | Jakub Hałun | [Bocian biały pod Wiślicą w województwie świętokrzyskim, 20250413 1103 3774.jpg](https://commons.wikimedia.org/wiki/File:Bocian_bia%C5%82y_pod_Wi%C5%9Blic%C4%85_w_wojew%C3%B3dztwie_%C5%9Bwi%C4%99tokrzyskim,_20250413_1103_3774.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Bocianie gniazdo | Jakub Hałun | [Bocianie gniazdo w Podolu, Świętokrzyskie, 20240629 1230 0067.jpg](https://commons.wikimedia.org/wiki/File:Bocianie_gniazdo_w_Podolu,_%C5%9Awi%C4%99tokrzyskie,_20240629_1230_0067.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Czapla lecąca | Alexis Lours | [Ardea cinerea flying 2022 03 06.jpg](https://commons.wikimedia.org/wiki/File:Ardea_cinerea_flying_2022_03_06.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Czapla paryska | Marie-Lan Taÿ Pamart | [Ardea cinerea Jardin des Plantes 20260101.jpg](https://commons.wikimedia.org/wiki/File:Ardea_cinerea_Jardin_des_Plantes_20260101.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Czapla siwa | Alexis Lours | [Ardea cinerea 2022 04 17 01.jpg](https://commons.wikimedia.org/wiki/File:Ardea_cinerea_2022_04_17_01.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Czapla zielona | Serebit | [Perched Green Heron.jpg](https://commons.wikimedia.org/wiki/File:Perched_Green_Heron.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Dzierzba długoogonowa | Hansatanu Roy | [Long-tailed Shrike (Lanius schach) perched on Saccharum.jpg](https://commons.wikimedia.org/wiki/File:Long-tailed_Shrike_%28Lanius_schach%29_perched_on_Saccharum.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Fibik czarny | Saiquaticlifeform | [Molting Black Phoebe (Sayornis nigricans) perched on a branch.jpg](https://commons.wikimedia.org/wiki/File:Molting_Black_Phoebe_%28Sayornis_nigricans%29_perched_on_a_branch.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Gniazdo łabędzia | Kahvilokki | [20200603 Cygnus olor 02.jpg](https://commons.wikimedia.org/wiki/File:20200603_Cygnus_olor_02.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Karmienie żołn | Петро Катеринич | [Бджолоїдка звичайна або щурка європейська.jpg](https://commons.wikimedia.org/wiki/File:%D0%91%D0%B4%D0%B6%D0%BE%D0%BB%D0%BE%D1%97%D0%B4%D0%BA%D0%B0_%D0%B7%D0%B2%D0%B8%D1%87%D0%B0%D0%B9%D0%BD%D0%B0_%D0%B0%D0%B1%D0%BE_%D1%89%D1%83%D1%80%D0%BA%D0%B0_%D1%94%D0%B2%D1%80%D0%BE%D0%BF%D0%B5%D0%B9%D1%81%D1%8C%D0%BA%D0%B0.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Lecący bielik | Christoph Müller (http://www.christophmueller.org) | [White tailed eagle raftsund square crop.jpg](https://commons.wikimedia.org/wiki/File:White_tailed_eagle_raftsund_square_crop.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Maskonur zwyczajny | Bouke ten Cate | [Papegaaiduiker - Atlantic puffin - Fratercula arctica 2.jpg](https://commons.wikimedia.org/wiki/File:Papegaaiduiker_-_Atlantic_puffin_-_Fratercula_arctica_2.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Para żołn | Sven Damerow | [Bienenfresser Paarung copia.jpg](https://commons.wikimedia.org/wiki/File:Bienenfresser_Paarung_copia.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Portret bielika | Magdalena Smyczek | [White-tailed Eagle near a lake.jpg](https://commons.wikimedia.org/wiki/File:White-tailed_Eagle_near_a_lake.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Sowa | Roger Heslop | [Owl perched on branch.jpg](https://commons.wikimedia.org/wiki/File:Owl_perched_on_branch.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Wrona czarna | Alexis Lours | [Carrion crow perched on a branch 01.jpg](https://commons.wikimedia.org/wiki/File:Carrion_crow_perched_on_a_branch_01.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Wężówka | Serebit | [Perched Sunning Anhinga.jpg](https://commons.wikimedia.org/wiki/File:Perched_Sunning_Anhinga.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Zimorodek | Alexis Lours | [Common Kingfisher 2025 09 28 03.jpg](https://commons.wikimedia.org/wiki/File:Common_Kingfisher_2025_09_28_03.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Zimorodek zwyczajny | Frank-2.0 | [Eisvogel kingfisher.jpg](https://commons.wikimedia.org/wiki/File:Eisvogel_kingfisher.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Złote żołny | Rusho127 (as part of Dhakar Pakhi: Choto Hoye Ashche Akash) | [Green Bee-eater in golden light.jpg](https://commons.wikimedia.org/wiki/File:Green_Bee-eater_in_golden_light.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Łabędź lecący | Flocci Nivis | [20200820 Cygnus olor 04.jpg](https://commons.wikimedia.org/wiki/File:20200820_Cygnus_olor_04.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Łabędź niemy | Peulle | [Mute swan drinking (4).jpg](https://commons.wikimedia.org/wiki/File:Mute_swan_drinking_%284%29.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Łabędź zimą | Аимаина хикари | [Cygnus olor Muromets island1.jpg](https://commons.wikimedia.org/wiki/File:Cygnus_olor_Muromets_island1.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Łowczyk andamański | Satdeep Gill | [Collared Kingfisher at Neil Island (Shaheed Dweep), South Andaman 02.jpg](https://commons.wikimedia.org/wiki/File:Collared_Kingfisher_at_Neil_Island_%28Shaheed_Dweep%29,_South_Andaman_02.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Łowczyk plażowy | Madhumita7 | [Collared Kingfisher Madhumita7.jpg](https://commons.wikimedia.org/wiki/File:Collared_Kingfisher_Madhumita7.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Żołna kasztanowogłowa | Aneekchanda | [Chestnut-headed Bee-eater, Bangladesh 1.jpg](https://commons.wikimedia.org/wiki/File:Chestnut-headed_Bee-eater,_Bangladesh_1.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Żołna lecąca | Joselodos | [Bee-eater flying in León, Spain.jpg](https://commons.wikimedia.org/wiki/File:Bee-eater_flying_in_Le%C3%B3n,_Spain.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Żołna modrosterna | Drsssuresh1961 | [Blue-tailed bee-eater image 4.jpg](https://commons.wikimedia.org/wiki/File:Blue-tailed_bee-eater_image_4.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Żołna zielona | Malaika the jackal researcher | [Asian Green Bee-eater in Gujarat.jpg](https://commons.wikimedia.org/wiki/File:Asian_Green_Bee-eater_in_Gujarat.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |

### Weather and sky

| Photo | Author | Source | Licence |
|---|---|---|---|
| Alpejska zima | Chrisi1964 | [Winter in den Schweizer Alpen 2024.jpg](https://commons.wikimedia.org/wiki/File:Winter_in_den_Schweizer_Alpen_2024.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Chmura burzowa | EricHamburg | [Wonder Valley Cumulonimbus Storm Coming.jpg](https://commons.wikimedia.org/wiki/File:Wonder_Valley_Cumulonimbus_Storm_Coming.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Cumulonimbus | Jakub Hałun | [Chmura burzowa na wschód od Krakowa, 20250904 1851 4432.jpg](https://commons.wikimedia.org/wiki/File:Chmura_burzowa_na_wsch%C3%B3d_od_Krakowa,_20250904_1851_4432.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Dwie żaglówki | Julian Lupyan | [Sunset Key and Sailboats, Florida, 2025.jpg](https://commons.wikimedia.org/wiki/File:Sunset_Key_and_Sailboats,_Florida,_2025.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Górska zorza | Niallbellcom | [Aurora at Moonset.jpg](https://commons.wikimedia.org/wiki/File:Aurora_at_Moonset.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Irlandzka zorza | David Kernan | [Aurora over Northern Ireland.jpg](https://commons.wikimedia.org/wiki/File:Aurora_over_Northern_Ireland.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Islandzka tęcza | Jakub Hałun | [Kirkjufell, Iceland, 20240714 1631 0713.jpg](https://commons.wikimedia.org/wiki/File:Kirkjufell,_Iceland,_20240714_1631_0713.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Kanadyjska zima | AnonymousUnknown author | [Canada winter landscape.jpg](https://commons.wikimedia.org/wiki/File:Canada_winter_landscape.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Kanadyjska zorza | Brunoresende29 | [Aurora Borealis over Vancouver BC.jpg](https://commons.wikimedia.org/wiki/File:Aurora_Borealis_over_Vancouver_BC.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Księżycowa zorza | GyozaDumpling | [Antelope Island Aurora and Moon.jpg](https://commons.wikimedia.org/wiki/File:Antelope_Island_Aurora_and_Moon.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Letnia chmura | W.carter | [Cute summer cloud over Tuntorp, Brastad.jpg](https://commons.wikimedia.org/wiki/File:Cute_summer_cloud_over_Tuntorp,_Brastad.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Mgły Toskanii | Giorgio Galeotti | [Morning - San Gimignano, Siena, Italy - March 27, 2016.jpg](https://commons.wikimedia.org/wiki/File:Morning_-_San_Gimignano,_Siena,_Italy_-_March_27,_2016.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Nadciągająca burza | Glenn Krieger | [Storm and the Mammatus.jpg](https://commons.wikimedia.org/wiki/File:Storm_and_the_Mammatus.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Noc perseidów | Stephan Sprinz | [Aurora and perseids.jpg](https://commons.wikimedia.org/wiki/File:Aurora_and_perseids.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Ogniste mammatusy | Cbaile19 | [Mammatus clouds, Pittsburgh, 2022-06-16, 01.jpg](https://commons.wikimedia.org/wiki/File:Mammatus_clouds,_Pittsburgh,_2022-06-16,_01.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Podwójna tęcza | Moekkifox | [Regenbogen in Norddeutschland.jpg](https://commons.wikimedia.org/wiki/File:Regenbogen_in_Norddeutschland.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Polska zorza | Aneta p | [Zorza polarna, Lucim-01.jpg](https://commons.wikimedia.org/wiki/File:Zorza_polarna,_Lucim-01.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Poranna mgła | Jakub Hałun | [Wisła wczesnym ranem poniżej zapory w Łączanach pod Krakowem, 20250105 0832 6930.jpg](https://commons.wikimedia.org/wiki/File:Wis%C5%82a_wczesnym_ranem_poni%C5%BCej_zapory_w_%C5%81%C4%85czanach_pod_Krakowem,_20250105_0832_6930.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Rzymski obłok | Jebulon | [Stormy sunset clouds over Rome, Italy.jpg](https://commons.wikimedia.org/wiki/File:Stormy_sunset_clouds_over_Rome,_Italy.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Smugi światła | Thennicke | [High altitude cumulus crepuscular rays near Nyngan, NSW.jpg](https://commons.wikimedia.org/wiki/File:High_altitude_cumulus_crepuscular_rays_near_Nyngan,_NSW.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Styryjska zima | Eligiusz Jakimowicz from Poland | [Winter landscape of Styria.jpg](https://commons.wikimedia.org/wiki/File:Winter_landscape_of_Styria.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Zamglona dolina | Jakub Hałun | [Zamglona dolina w Witowie w powiecie proszowickim, 20241020 0808 6322.jpg](https://commons.wikimedia.org/wiki/File:Zamglona_dolina_w_Witowie_w_powiecie_proszowickim,_20241020_0808_6322.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Zaśnieżona ścieżka | Fons Heijnsbroek from Amsterdam, Netherlands | [2010.01 - 'Photo of Dutch Winter nature', a view on a Dutch winter landscape with snow, in the dunes area around Haarlem; nature photography in the public domain by Fons Heijnsbroek, The Netherlands (27696197256).jpg](https://commons.wikimedia.org/wiki/File:2010.01_-_%27Photo_of_Dutch_Winter_nature%27,_a_view_on_a_Dutch_winter_landscape_with_snow,_in_the_dunes_area_around_Haarlem;_nature_photography_in_the_public_domain_by_Fons_Heijnsbroek,_The_Netherlands_%2827696197256%29.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Zaśnieżone wydmy | Fons Heijnsbroek from Amsterdam, Netherlands | [2010.01 - 'Photo of Dutch Winter nature', Dutch snow-landscape in the dunes , winter of 2010; Nature photography in the Netherlands by Fons Heijnsbroek, in the public domain; geotagged landscape picture in The Netherlands (27114819613).jpg](https://commons.wikimedia.org/wiki/File:2010.01_-_%27Photo_of_Dutch_Winter_nature%27,_Dutch_snow-landscape_in_the_dunes_,_winter_of_2010;_Nature_photography_in_the_Netherlands_by_Fons_Heijnsbroek,_in_the_public_domain;_geotagged_landscape_picture_in_The_Netherlands_%2827114819613%29.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Zimowy zmierzch | Triplec85 | [2017-01-20 Blick auf Werbach und Hochhausen (Tauberbischofsheim) bei Sonnenuntergang im Winter - 1.jpg](https://commons.wikimedia.org/wiki/File:2017-01-20_Blick_auf_Werbach_und_Hochhausen_%28Tauberbischofsheim%29_bei_Sonnenuntergang_im_Winter_-_1.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |

### Interiors

| Photo | Author | Source | Licence |
|---|---|---|---|
| Katedra Albi | Marc-Julien-Photography | [Albi-cathedral-nave-blue-ceiling.jpg](https://commons.wikimedia.org/wiki/File:Albi-cathedral-nave-blue-ceiling.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Katedra Canterbury | Andy Li | [Nave, Canterbury Cathedral 2024-12-29.jpg](https://commons.wikimedia.org/wiki/File:Nave,_Canterbury_Cathedral_2024-12-29.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Katedra Chester | Michael D Beckwith | [Chester Cathedral Nave 1.jpg](https://commons.wikimedia.org/wiki/File:Chester_Cathedral_Nave_1.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Katedra Durham | Michael D Beckwith | [Durham Cathedral Nave.jpg](https://commons.wikimedia.org/wiki/File:Durham_Cathedral_Nave.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Katedra Ely | Michael D Beckwith | [Ely Cathedral Nave And North Transept.jpg](https://commons.wikimedia.org/wiki/File:Ely_Cathedral_Nave_And_North_Transept.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Katedra Oliwska | Gerda Arendt | [Oliwa Cathedral, nave towards altar.jpg](https://commons.wikimedia.org/wiki/File:Oliwa_Cathedral,_nave_towards_altar.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Katedra spirska | Immanuel Giel | [Nave of Speyer Cathedral.jpg](https://commons.wikimedia.org/wiki/File:Nave_of_Speyer_Cathedral.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Katedra Troyes | NateBergin | [02 Troyes Cathedral Nave Off Center.jpg](https://commons.wikimedia.org/wiki/File:02_Troyes_Cathedral_Nave_Off_Center.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Klasztor Hieronimitów | Jakub Hałun | [Cloister of the Jerónimos Monastery in Belém, Lisbon, 20250604 1304 9160.jpg](https://commons.wikimedia.org/wiki/File:Cloister_of_the_Jer%C3%B3nimos_Monastery_in_Bel%C3%A9m,_Lisbon,_20250604_1304_9160.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Klementinum | Derbrauni | [Baroque library hall of Clementinum 01.jpg](https://commons.wikimedia.org/wiki/File:Baroque_library_hall_of_Clementinum_01.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Krużganek grenadzki | Jebulon | [Columns cloister Monastery San Hieronimo, Granada, Andalusia, Spain.jpg](https://commons.wikimedia.org/wiki/File:Columns_cloister_Monastery_San_Hieronimo,_Granada,_Andalusia,_Spain.jpg) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Pałac Pena | Dale Cruse - 10M views from San Francisco, CA, USA | [Royal Opulence The Great Hall of Pena Palace in Sintra (54937254065).jpg](https://commons.wikimedia.org/wiki/File:Royal_Opulence_The_Great_Hall_of_Pena_Palace_in_Sintra_%2854937254065%29.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Sklepienie | Zairon | [Dublin John's Lane Church Interior Nave Vault.jpg](https://commons.wikimedia.org/wiki/File:Dublin_John%27s_Lane_Church_Interior_Nave_Vault.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Stara sala | Sergej Majboroda | [Backplate – Old Hall DSC 4196 RAW-Export (Sergej Majboroda via Poly Haven).png](https://commons.wikimedia.org/wiki/File:Backplate_%E2%80%93_Old_Hall_DSC_4196_RAW-Export_%28Sergej_Majboroda_via_Poly_Haven%29.png) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Zamek Vianden | Dguendel | [Vianden, die Burg, Speiseraum mit Kamin.jpg](https://commons.wikimedia.org/wiki/File:Vianden,_die_Burg,_Speiseraum_mit_Kamin.jpg) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |

## The game

**Literaki Online — Source Licence.** © 2026 Robert Maron.

**This is not an open-source licence**, and its own text says so first: conditions 1–3 are BSD
3-Clause verbatim, but two further conditions restrict **commercial use** and **automated access**,
which places it outside the OSI definition.

⚠️ **The source is not published.** The code is in a private repository, and this is the licence it
carries there: it is written so that, if the source is ever opened, it is opened so the game's
fairness can be inspected and not so the game can be resold. **Checking a deal does not wait on
that** — the commitment on the table card and the check on the result screen work today and need no
source at all. [How the tiles are drawn](Randomness) sets out the whole mechanism, and says where
that check stops.

For a player, in practice:

- Playing, personal use, education and research: **free, no permission needed.**
- A paid, subscription-funded or ad-funded service built on it: **written permission first.**
- **No bots.** Automated or unattended play, move solvers, bulk querying, scraping and rate-limit
  circumvention are not permitted against a server run by the copyright holder.

<a id="weather"></a>

## Weather context for bot chat

At a table where the host turned bot chat on, the bots may mention the weather. It is always
**Warsaw's**: the server fetches a forecast for fixed Warsaw coordinates from MET Norway's
Locationforecast API and keeps it in a cache. It never requests, infers or stores a player's
location, and the bots are told that Warsaw is not where any player is.

- **Source and attribution:** Data from [MET Norway](https://api.met.no/doc/TermsOfService). The
  app shows the same line when you enrol in the bot chat test.
- **Forecast API:**
  [MET Norway Locationforecast documentation](https://api.met.no/weatherapi/locationforecast/2.0/documentation).
- It is forecast data, not an observation. A forecast more than two hours old, or one that could
  not be fetched, is not handed to the bots at all.

## The name

**"Literaki"** is a word game created in 2002 by **Marek Futręga** for kurnik.pl, where its
originator describes it as belonging to the public domain. This project makes **no trademark claim**
to the name and is **not affiliated** with kurnik.pl or with any other operator of a game by that name.
