# How the bots play

*This page is in English only. The start pages carry the short version in all four languages.*

Every bot sees exactly what you see: its own rack, the board, the history, and how many tiles are
still unseen. It never sees your rack or the order of the bag — a leak would be a defect, and the
code is guarded against one.

The eight levels and their figures are on [Playing with bots](Playing-bots); six of them also carry their
current figure beside their name in the waiting room, and **that is the source**; Bà Triệu and Żubr
carry a note instead. At a Polish table on the STANDARD or BROAD word list the figures are lower,
because the bots there know fewer words; the [Polish page](Boty) has both columns. This page is how
they decide.

## What actually separates the levels

| level | how it chooses a move |
|---|---|
| **Janko** | Sees every move and **draws a ceiling on each one that he will not go past**: mostly about 4 points (5 at a Polish table), now and then far more, so a big move is sometimes within reach. Refusal, not blindness. When nothing is under the ceiling he passes. |
| **Gniewko** | The same, with the ceiling from 5 points (6 at a Polish table). When nothing is under it he plays his cheapest move instead of passing. |
| **Jagienka** | **Misses moves.** Finds about a fifth of ordinary ones, a sixth of those laid alongside existing tiles, and less of a word with every letter past the second. At a Polish table, since 1 November 2026, she sees every move instead and draws a ceiling on each one, never under 100 points. |
| **Bà Triệu** | Draws one of the six other engines anew **before every move**. |
| **Brynhildr** | Finds about half the ordinary moves. At a Polish table, since 23 October 2026, she plays differently: she recalls words much as a person does and notices a move by where it lies on the board, about 19 points a game weaker than before. Since 27 October 2026 she also matches her strength to the player there (below). Her old self is frozen as **the reference bot** (below). |
| **Thalia** | Grażyna's evaluation **without the lookahead**, and one concession: inside a narrow window she takes the first move that **opens two word premiums**, deliberately, and pays a few points a game for it. |
| **Grażyna** | The best move by score plus the value of the tiles she keeps. She never misses one. |
| **Żubr** | The strongest: the only one that plays each candidate out over many sampled positions and solves the endgame exactly. Below. |

> **Polish tables only: which words a bot knows.** At a Polish table a bot looks for moves only among common words, so it plays more like a person. Janko, Gniewko, Jagienka and Brynhildr use [POP00](https://github.com/robmar-net/literaki-slownik/wiki/Slownik-POP00) (the most common words, in their usual forms). Bà Triệu, Thalia and Grażyna use [POP](https://github.com/robmar-net/literaki-slownik/wiki/Slownik-POP) (words common in texts). Żubr knows the table's whole list. At an SJP table (the sjp.pl list) a bot takes from those lists only the words SJP also has (POP00/SJP and POP/SJP). At an older STANDARD or BROAD table, created before 14 October 2026, Janko, Gniewko and Jagienka use [POP0](https://github.com/robmar-net/literaki-slownik/wiki/Slownik-POP0). The table's list ([STANDARD](https://github.com/robmar-net/literaki-slownik/wiki/Slownik-STANDARD), [BROAD](https://github.com/robmar-net/literaki-slownik/wiki/Slownik-BROAD) or SJP) still checks every word. In English, Spanish and Ukrainian nothing changes. What it costs a bot: [Bots on smaller dictionaries](https://github.com/robmar-net/literaki-slownik/wiki/Boty-na-mniejszych-slownikach) (in Polish).

**Four of them look one move ahead** over the moves they noticed — Gniewko, Jagienka, Brynhildr and
Grażyna. Janko is left out on cost, Thalia on purpose, and Żubr searches differently.

A weaker level is not always a blinder one: Janko and Gniewko see everything Grażyna sees and
decline it, while Brynhildr, and Jagienka away from a Polish table, genuinely overlook moves. Both make a weaker opponent, and
they feel completely different across the board.

**The table's word list matters too.** At a Polish table every level but Żubr knows only common
words (the note above). On STANDARD or BROAD its figure is lower: Janko and Gniewko by about 10
points, because their ceiling bounds them anyway; Jagienka, Thalia and Grażyna by 30–40.
Those figures are measured against the reference bot, which knows only common words too (POP), and they were
measured before Janko, Gniewko and Jagienka moved from POP0 to POP00. At an SJP table the cards
still show the figures measured before the bots there knew only common words. Both are waiting
for a new measurement, except Jagienka's: re-measured on 31 October 2026, about 230 points a game
against the reference bot at a STANDARD and at an SJP table alike. Brynhildr herself was re-measured on 24 October 2026: about 310 points a
game against the reference bot, at a STANDARD and at an SJP table alike.

**Brynhildr's strength is set per game at a Polish table** (since 27 October 2026). A new player
or a guest meets her at about 340 points a game against the reference bot on STANDARD or BROAD and
about 350 on SJP: the figure on her card. Once a player has finished 10 games with her, just the
two of them, from an account and without resigning or running out of time, she takes the median of
that player's scores over the last 10 (the middle score, not the average) and plays one measured
step above it: from about 260 to about 450 points a game. With
several such players at the table the highest median decides. She never shows anyone the figure.

## Żubr

The strongest level and the one still being developed. The app shows her no figure on purpose —
*see and judge for yourself*. Which module decides depends on how many tiles are left in the bag:

- **Bag open.** She takes the promising moves — the top seven, anything within six points of the
  best, and every move that opens a word premium or keeps a rack ready for a bingo — and plays
  each out in 21 sampled "worlds": guesses of your rack and of the bag, consistent with
  everything she has not seen. Then she plays the move that did best on average.
- **One to seven tiles left.** A separate small-bag module: who empties the bag and who draws next
  change the position.
- **Bag empty.** An exact search to the end of the game, up to a node budget, which records
  honestly whether the answer was exact or cut short.
- **Playing for the win.** At a two-player table she values a move by her chance of winning rather
  than by the points: a draw counts as half a win, and the margin only breaks a tie. So across the
  sampled worlds she picks the move that wins most often, and in the endgame she first proves
  whether a move wins, draws or loses. At a table of three or four she still plays for the margin.
- **Throughout.** The worth of the tiles kept on the rack comes from a table fitted over tens of
  thousands of bot games, per language.

Measured in the laboratory — Polish table, bots against bots, 300 pairs (600 games) each:

| | points a game |
|---|---|
| v0 against Grażyna | **+6.56**, 95 % CI [+5.34, +7.78] |
| v1, playing for the margin, against Grażyna | **+11.0**, 95 % CI [+3.92, +18.08] |
| v1 against v0 | +4.4, [−1.7, +10.6] — **not established** |
| v1 playing for the win, **in production**, against Grażyna | **+9.0**, 95 % CI [+2.0, +16.0] |

Playing for the win was switched on deliberately without a demonstrated gain: head to head, 800
pairs, it won 51.1 % of games against the same Żubr playing for the margin, 95 % CI [49.3 %,
53.0 %], which includes an even split, and it scored about 3 points a game fewer. Against Grażyna
nothing got worse that the measurement could see.

v1 costs about **8.6×** the computation of v0, a price accepted deliberately. So: stronger than
Grażyna by a small, confirmed margin, and **neither unbeatable nor optimal** — a tournament result
is not a proof of optimal play. She is also the slowest level: in the laboratory her midgame
search took about 2.7 s on average and 28.6 s at its slowest, well inside the minute after which the
server passes for a bot. What you wait at the table is that plus the table's own pace.

Against the reference bot, in every language — measured just before she started playing for the
win — she scores about as many points as Grażyna, and the reference bot scores 10 to 14 fewer
against her. So she wins more often: 92 %, 91 %, 88 % and 90 % of her games
(Polish, English, Spanish, Ukrainian), against Grażyna's 89 %, 89 %, 85 % and 89 %. In Ukrainian that
win-share advantage is small and **not established**; the point advantage holds in every language.

At any Polish table she is the only level that knows the table's whole list.

By temperament she is a friendly, fearless soldier, and she talks that way in the bot chat.

## How the figures are measured

**Every figure is measured against one opponent, the reference bot.** It is Brynhildr as she played
until 23 October 2026, frozen together with her old word list (POP at a Polish table): it never
takes a seat, it exists only to measure against, and it does not change. When Brynhildr changed at
Polish tables the yardstick stayed where it was, so every figure measured before still means what
it meant. In English, Spanish and Ukrainian Brynhildr still plays exactly like it.

- **Paired games.** The same deals are played twice with the seats swapped, so the luck of the draw
  cancels and the first-move advantage — about 1.8 points — is not read as strength.
- **Everything pinned.** Each laboratory run fixes the dictionary, the letter pack and the leave
  table by hash and records the commit it ran on. The same manifest replays the same games.
- **A control before any measurement.** The instrument must first reproduce a known result —
  the reference bot against itself, 359.4 points a game in Polish. If it cannot, nothing it says is
  published: a reading from an instrument that reproduces nothing known is a number, not a
  measurement.
- **Uncertainty is reported** — every laboratory reading carries its standard error and a 95 %
  interval. The figures on the cards are those readings, rounded.
- **The rules are fixed before the run**: how many games, when to stop, what counts as better. When
  a result passes on strength and fails on cost, that call is made openly rather than quietly.
- **A second Polish ladder, on STANDARD,** measured with the common-word lists in force (the
  reference bot among them). A BROAD table shows the same figures. Its control is still the reference bot against itself
  on the SJP list.
- **6000 games per pair** for the ladder, every level against the common opponent, in each of the
  four languages (Żubr in Polish: 1500).

> [!WARNING]
> Two limits, stated rather than implied. These are **bots against bots — nobody has measured a bot
> against a person**, and a player's score sits somewhere between the rows. And the laboratory
> comparisons on this page come from a **Polish** table; only the ladder is measured in all four
> languages.

## Where Żubr goes next

Open work, one line each:

- **Judge every change by wins, not points.** She already plays for the win; the laboratory still
  decides most questions on the point margin.
- **Solve the endgame completely more often.** The node budget still cuts the search short on a
  good share of empty-bag turns, and more often at the paces that leave her the smaller budget.
- **Treat the small bag properly.** With one to seven tiles left, consider every possible draw
  instead of assuming a naive opponent.
- **Read the opponent's rack from their play** instead of treating every unseen tile as equally
  likely. A cheap hook while a long lane stands open says something.
- **Find which part of v1 earns the gain**, and the cheapest version that keeps it.
- **A leave table fitted from Żubr's own games**, rather than borrowed from Grażyna's.
- **A different search for hidden information** — information-set Monte-Carlo tree search instead
  of sampled worlds.
- **More varied opponents**, with one held back for confirmation.
- **Every language.** The code is language-agnostic, but all of this was tuned on Polish.

The methods come from the public literature on machine play: Sheppard 2002 on rack evaluation,
simulation and endgame play; Richards and Amir, IJCAI 2007, on inferring an opponent's rack;
Cowling, Powley and Whitehouse, IEEE TCIAIG 2012, on information-set Monte-Carlo tree search;
Zinkevich and others, NeurIPS 2007, on regret minimisation; Appel and Jacobson, CACM 1988, and
Gordon, 1994, on generating moves from a dictionary automaton. **The implementation here is our
own — no code and no data is copied.** Figures published for other games do not carry over to
Literaki, which is why everything is measured again here.
