# Licences and attribution

*One page, in English, for all four languages. Licence terms translated four times are four texts
that can disagree, and none of the four word-list licences is mine to reword. The full texts are
`LICENSE` and `NOTICE` in the source repository — which is private — and those govern; this is a
summary that discharges the attribution the licences require.*

## The word lists

The words this game is played with are **not mine**. Four third-party lists, each under its own
licence, none of them covered by the licence of the game.

### polski — SJP.pl

- **Source:** <https://sjp.pl/sl/growy/>, list version `20260820`, 3 240 471 entries
- **Licence:** offered as GPL 2 **or**, at the recipient's option, **Creative Commons Attribution
  4.0 International** — <https://creativecommons.org/licenses/by/4.0/>. This project relies on CC BY 4.0.
- **Attribution:** *"Słownik języka polskiego"* word list, © sjp.pl contributors, licensed under
  CC BY 4.0.
- **Used exactly as published.** No entry added, removed or rewritten.
- ⚠️ **The word *meanings* the game shows are a different text under different terms** — not
  this list, and not CC BY 4.0. See below.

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

## The word meanings — shown by permission, not by licence

The game also shows **what a Polish word means**: at a table played with the Polish tiles, hold a
tile on the board and its word's entry is read from <https://sjp.pl>. 🔴 **That text is not the word
list above, and no licence covers it.** The list is offered under GPL 2 or CC BY 4.0; the
explanations on sjp.pl carry no licence anywhere on the site — they were written by the site's
contributors and remain theirs.

- **Polish only, because sjp.pl is a dictionary of one language.** Meanings are offered at Polish
  tables and nowhere else; at an English, Spanish or Ukrainian table no held tile asks. What is
  translated is the *interface*, not the dictionary.
- **Shown with permission.** The **SJP.PL team** gave it by e-mail on **2026-09-23**, in answer to
  a written request. The app says so on the screen that shows a meaning, in whichever of its six
  interface languages the player is reading: *"The meanings come from the sjp.pl dictionary and
  are shown with the permission of the SJP.PL team."*
- **Attribution is the link, and only the link.** At the team's own request the credit is
  *"źródło: sjp.pl/SŁOWO"* — **no contributor name and no date**. Every such link points at the
  entry it quotes and opens in a new tab.
- **Nothing is redistributed.** No dump, no mirror, no copy on this project's volume. One page is
  fetched when one player holds one tile; the answer is kept **in memory for a week**, so a second
  look the same evening costs sjp.pl nothing, and a restart forgets all of it.
- **Nothing is reworded.** What the entry says is shown as the entry says it, under its address.
- **The words asked for are wider than the playing list.** A word that list does not hold can
  still have its meaning shown — drawn in red, with a note that it cannot be played. So the
  addresses this game asks of sjp.pl are **not** a subset of the 3 240 471 entries described above.
- ⚠️ **What is not in hand, said rather than implied: nothing about a rate or a volume.** No limit
  was granted and none was promised. Every bound on the fetching is **this project's own restraint,
  not the site's** — signed-in players only, a per-IP limit, two requests in flight at a time, one
  to fifteen lower-case letters, and the week's cache above.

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

## Optional weather context for bot chat

Literaki is preparing an optional weather context for bot chat. When it is available, the backend
will request forecast data for fixed Warsaw coordinates from MET Norway's Locationforecast API. It
will not request, infer or store a player's location.

- **Source and attribution:** Data from [MET Norway](https://api.met.no/doc/TermsOfService).
- **Forecast API:**
  [MET Norway Locationforecast documentation](https://api.met.no/weatherapi/locationforecast/2.0/documentation).
- Forecast data may be stale or unavailable. In that case, bots must not invent weather conditions.

## The name

**"Literaki"** is a word game created in 2002 by **Marek Futręga** for kurnik.pl, where its
originator describes it as belonging to the public domain. This project makes **no trademark claim**
to the name and is **not affiliated** with kurnik.pl or with any other operator of a game by that name.
