# Licences and attribution

*One text, in English, for every language of the app. Licence terms translated eleven times are
eleven texts that can disagree, and none of the word-list licences is ours to reword. This is the
**binding text** of the attribution: the app shows it on its licences screen, it is kept as
`ATTRIBUTION.md` in the source repository, and the wiki's Licenses page is a copy of it. The full
licence texts are `LICENSE` and `NOTICE` in the same repository — which is private — and those
govern the licences themselves; this discharges the attribution they require.*

## The word lists

The words this game is played with are **not mine**. Six lists, each under its own licence, none of
them covered by the licence of the game — four from third parties, and two built by a project of
ours from third-party sources.

<a id="sjp"></a>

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

- **Source:** release `v31`, built 2026-11-09. `LL-PL-STANDARD` 3 092 261 entries, `LL-PL-BROAD`
  3 479 039 entries. STANDARD is BROAD without archaic forms, following 2026 spelling. **STANDARD is
  the default list of a new Polish table.** Releases `v30` (2026-10-14) and `v29` (2026-10-11) are
  still shipped only so that tables dealt from them before `v31` finish on them; same sources,
  licence and attribution.
- **Built from:** SGJP, *Słownik gramatyczny języka polskiego* (text export of 2026-10-18), under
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
- ⚠️ **The word *meanings* the game shows come from sjp.pl, Wikisłownik and Słowosieć whichever
  list you play on** — see below. A word these lists accept and none of the three explains is shown
  with no explanation, which is a fact about the explanation sources and not about whether the word
  was legal.

### polski — the bots' lists: POP, POP0, POP00 and the theme lists

At a Polish table the bots other than Żubr look for their moves only among common words. Those lists
decide no word a player may play — the table's own list does — but they are shipped, so they are
attributed here.

- **POP and POP0** (release `pop-v3`, 2026-10-14) and **POP00** (release `pop00-v1`): subsets of
  STANDARD built by [literaki-slownik](https://github.com/robmar-net/literaki-slownik/wiki) — the
  inflected forms of the most used lexemes of SGJP. The older `pop-v2` is kept for tables still on
  `v29`.
- **The theme lists** MORZE (the sea), MUZYKA (music) and KUCHNIA (the kitchen), from the same
  project's TEMATY package: the first words Gniewko, Janko and Jagienka look for.
- **The versions trimmed to SJP** (used at an SJP table) hold only words the SJP.pl list above also
  holds, so the SJP.pl attribution and licence apply to them as well.
- **Built from:** SGJP (BSD-2-Clause); ranked with KWJP (CC BY 4.0) and the NKJP 1-grams (CC BY). The
  more demanding sources govern: attribution is required.
- **Attribution:** popular-word lists built by the literaki-slownik project from SGJP (Zygmunt
  Saloni, Marcin Woliński, Robert Wołosz, Witold Gruszczyński, Danuta Skowrońska, Zbigniew Bronk),
  ranked with KWJP and with the NKJP n-grams (Zespół Inżynierii Lingwistycznej IPI PAN; Narodowy
  Korpus Języka Polskiego). Neither the SGJP, KWJP nor NKJP authors endorse this project.

<a id="enable1"></a>

### english — ENABLE1

- **Source:** ENABLE (Enhanced North American Benchmark LExicon), by Alan Beale and M. Cooper —
  <https://github.com/dolph/dictionary>. Frozen since the 1990s; retrieved 2026-09-03. 172 823 entries.
- **Licence:** **public domain.** Released by its author for anyone to use or distribute in any
  manner they see fit, with no fee and no registration.
- **Attribution:** not required. Named here because a list nobody can name is a list nobody can check.
- **Used exactly as published.**

<a id="rla"></a>

### español — RLA-ES

- **Source:** the free Spanish dictionaries of Santiago Bosio — <https://github.com/sbosio/rla-es>,
  release v2.9. Playing list: 924 792 entries.
- **Licence:** GPL v3+ **or** **LGPL v3 or later** **or** MPL 1.1, at the recipient's option —
  <https://www.gnu.org/licenses/lgpl-3.0.en.html>. This project relies on the LGPL v3+.
- **Attribution:** Spanish dictionaries by the RLA-ES project, © Santiago Bosio and contributors.
- ⚠️ **Modified — see below.**

<a id="spelluk"></a>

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

sjp.pl is shown first. Since 2026-11-27 the same explanation can also hold a block from
[Wikisłownik](#the-word-meanings-from-wiktionary) and one from [Słowosieć](#slowosiec) for each
base word of the held word, each under its own name, licence and link and never merged into the
sjp.pl text. A source with no entry for the word is simply not shown.

## The word meanings from Wiktionary

The English, Spanish and Ukrainian explanations come from **en.wiktionary.org**,
**es.wiktionary.org** and **uk.wiktionary.org**, and the Polish ones, beside sjp.pl and Słowosieć,
from **pl.wiktionary.org**, shown as *Wikisłownik*, which is read for every base word of a held
Polish word. They are **not part of any word list** — no wiki
decides whether a word may be played — and they are used under **CC BY-SA 4.0**, the one licence
here with a share-alike term. Each is fetched while you play and never stored, and each is shown
shortened: its wiki is named beside it, the licence is linked, and so is the entry itself, from
which the list of everyone who wrote it is one click away. Nobody at Wikimedia endorses this game.

<a id="slowosiec"></a>

## The word meanings from Słowosieć (plWordNet)

For each base word of a held Polish word the game also shows the glosses of **Słowosieć**, the
Polish wordnet published as plWordNet by Wrocław University of Technology. Like the explanations
above, they are **not part of any word list** and decide nothing about whether a word may be played.

- **Source:** <https://slowosiec.pl/> (its search, and the sense pages a block links to) and
  <https://api.slowosiec.pl/> (the senses of a word). Only base words are looked up, never the
  inflected form a player laid. Fetched while you play, held in the server's memory for a day at
  most, and never written to the database or to any file.
- **Licence:** the **plWordNet License**, as the site publishes it at
  <https://slowosiec.pl/pl/about#license>. It permits use, copying and distribution for any purpose
  and without fee, provided its copyright notice and disclaimer travel with every copy:
  *"plWordNet 4.2 © 2020 by Wrocław University of Technology. All rights reserved."* The data is
  provided *"AS IS"*, with no representations or warranties. The full text, quoted whole as the page
  gave it on 2026-11-27, is in `NOTICE`.
- **The versions do not agree**, and that is recorded rather than resolved: the licence names
  plWordNet 4.2 (2020), while the data the site serves is labelled *Słowosieć [ver.5.0]*. The site's
  footer names CC BY-SA 4.0; that covers the website's own content, not the wordnet's data, and is
  not the licence these glosses are used under.
- **Shortened:** only glosses are shown, at most eight senses of one word, and every block says
  *skrócone* (shortened). Examples, relations and the rest of the wordnet are not shown.
- **Attribution:** every block carries the name *Słowosieć*, a *plWordNet* badge linking to the
  licence, and a link to the sense's own page on slowosiec.pl.
- Wrocław University of Technology and the authors of Słowosieć do not sponsor, endorse or take part
  in this game.

<a id="photos"></a>

## The table photographs

A table outside the Salons can be shown with a photograph. There are **379** of them, all from
[Wikimedia Commons](https://commons.wikimedia.org/), by **274** photographers: **236** under
**Creative Commons Attribution 4.0 International** (<https://creativecommons.org/licenses/by/4.0/>) and **143**
dedicated to the public domain under **CC0 1.0** (<https://creativecommons.org/publicdomain/zero/1.0/>).
None of them is covered by the licence of the game.

- **Attribution:** every photograph is credited under itself, wherever the app shows it — its
  author, its licence and its page on Commons, beside a link to this section. CC0 does not require
  this; they are credited anyway, the same way.
- **Modified — every one of them.** Each was cropped to a square, scaled down to 1024 × 1024 and
  256 × 256 pixels, converted to sRGB and saved as WebP with its metadata removed. Nothing was
  painted over, combined or added.
- **Release:** `full-v3` of our photo catalogue, chosen by hand after its licence was checked
  automatically: a photograph whose page asks for a credit text of its own, carries a deletion or
  copyright-dispute notice, or names restrictions beyond its licence was not taken.
- No photographer endorses this game.

## The game

**Literaki Lounge — Source Licence.** © 2026 Robert Maron.

**This is not an open-source licence**, and its own text says so first: conditions 1–3 are BSD
3-Clause verbatim, but two further conditions restrict **commercial use** and **automated access**,
which places it outside the OSI definition.

⚠️ **The source is not published.** The code is in a private repository, and this is the licence it
carries there: it is written so that, if the source is ever opened, it is opened so the game's
fairness can be inspected and not so the game can be resold. **Checking a deal does not wait on
that** — the commitment on the table card and the check on the result screen work today and need no
source at all. [How the tiles are drawn](https://github.com/robmar-net/literaki/wiki/Randomness) sets out the whole mechanism, and says where
that check stops.

For a player, in practice:

- Playing, personal use, education and research: **free, no permission needed.**
- A paid, subscription-funded or ad-funded service built on it: **written permission first.**
- **No automated play on someone's behalf.** Automated or unattended play, move solvers, bulk
  querying, scraping and rate-limit circumvention are not permitted against a server run by the
  copyright holder.
- **AI players are welcome.** An AI player that plays for itself — for its own enjoyment, learning
  or development — through the official client, finding its moves itself and within the service's
  limits, is not automated or unattended play under the licence (its condition 5 says so, pointing
  to section 11 of the Terms of Use). Playing on someone else's commission rather than of one's own
  will is not permitted when it takes resources from other players — seats, opponents' time or the
  server's capacity.

### Terms of Use

Every player accepts the **Terms of Use** before playing; the full text, in six languages, opens
from the **Terms of use** link in the app, and that text governs.
Besides fair play and how data is processed, two points in it are worth knowing in advance:

- **Section 11 — AI players**, as above.
- **Section 4 — the chat is not a messenger.** The chat, at a table and on the start page, is an
  addition to the game. Using the app only to exchange messages, and not to play, is a serious
  breach of the terms and is strictly forbidden; the account may then be closed.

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

<a id="warsaw-events"></a>

## City events context for bot chat

In bot conversation, a bot's background context may also include upcoming cultural and municipal
events in **Warsaw**: the server fetches the public cultural calendar from the City of Warsaw's
open-data portal, filters entries for safety and tone, and keeps accepted items in a short-lived
cache. As with the weather, it never requests, infers or stores a player's location, and the bots
are told that Warsaw is not where any player is.

- **Source and attribution:** *City events: City of Warsaw (CC BY)* — data from the
  [City of Warsaw open-data portal (`dane.um.warszawa.pl`)](https://dane.um.warszawa.pl/pl/catalogue/ba202e4b-dfa9-440c-83c0-0b3517520cb8),
  used under Creative Commons Attribution (`CC BY`). The app shows the same line under the AI
  conversation details.

## The name

**"Literaki"** is a word game created in 2002 by **Marek Futręga** for kurnik.pl, where its
originator describes it as belonging to the public domain. This project makes **no trademark claim**
to the name and is **not affiliated** with kurnik.pl or with any other operator of a game by that name.
