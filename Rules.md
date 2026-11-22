# Rules

Literaki is a crossword tile game on a 15×15 board. One thing sets it apart: **the
bonus is carried by the colour of the square, and what counts is the match** — not the square alone
and not the letter.

## Colours — this is the game

A tile played on a coloured square is worth **three times its value** if **its own colour matches
the square's**. A tile of any other colour scores plainly: **there is no penalty for a mismatch**.

A tile's colour is not arbitrary — it follows directly from its value:

| Value | Colour | How many | Tiles |
|---|---|---|---|
| **1** | yellow | **68** | ![A E I L N O R S T U](images/tiles-en-yellow.png) |
| **2** | green | **15** | ![B C D G M P](images/tiles-en-green.png) |
| **3** | blue | **11** | ![F H K V W Y](images/tiles-en-blue.png) |
| **5** | red | **4** | ![J Q X Z](images/tiles-en-red.png) |
| **0** | white | **2** | ![blank](images/tiles-en-white.png) The blank — no colour, so it never takes a letter bonus. |

**100 in all.** You do not have to keep count in your head: the **Remaining** button shows the
full pool, less what is on the board and on your own rack.

These are **every** tile the English bag holds. Each language has its own set: the Spanish bag
has no **k** or **w** at all, and the Polish one no **q**, **v** or **x** — a letter with no
tile cannot be played, not even with a blank.

## Word squares

Squares marked **2×** and **3×** multiply the **whole word**, whatever the colours. If one word
covers two 2× squares, the multipliers **compound**: the word is ×4, not ×2.

A square's bonus counts **once** — only in the move that covered it. Later words running through an
occupied square score without it.

## Rack, bag and bingo

- Rack: **7 tiles**, refilled to seven after every move while the bag lasts.
- In the bag at the start: all **100 tiles** from the table above.
- Playing **all seven tiles** in one move is a **bingo**: **+50 points**, added **after** the word
  multipliers.

## Exchanging

An exchange is a **move**, not a free skip — it costs your turn exactly as playing a word does. It
has two limits:

- at most **3 exchanges per game**, per player;
- the bag must hold **at least 7 tiles**, or the exchange is unavailable.

<a id="checking"></a>

## Word checking

When you create a table you pick one of two modes, and it applies to everybody at that table.

**Auto-validation** — *a word outside the dictionary cannot be played*, unless the
next player accepts it (see below). Legality hints are on, so
you can see whether a word will pass before you commit it.

**Challenge** — *the next player may challenge the word*. A wrong challenge costs a turn. Legality
hints are off: the risk runs both ways, as at a table with real tiles.

### A word off the list

At auto-validation, with no bot at the table, a word that is not on the list need not be lost. The
game asks whether to leave the decision to the next player. When the next player opens the board,
they see a window: who played, which words were formed and which of them are not on the list. They
may accept the word or not.

- **Accept:** the word stays with its points, and the next player plays their turn. If the word
  plays away the mover's last tiles with the bag empty, the game ends.
- **Don't accept:** the move goes back and the mover plays something else. Everyone at the table
  has already seen their letters.
- This can be done at most 2 times in one turn. The count starts again on the next turn.
- Whoever creates the table chooses under **Words off the list**: "The next player decides" (the
  default) or "Rejected at once".

### Which dictionary decides

For Polish, you pick one of three word lists when you create a table. The default is **STANDARD**, beside
**BROAD** — both built by us: STANDARD without archaic forms, BROAD including them. The third is
**SJP**, the sjp.pl list, and it stays on offer. The create screen remembers the list of your last
table, and the Parlours play on STANDARD. A table keeps its list for the whole game. The table's list
checks the words; the bots other than Żubr play only common words from it —
[more on the bots page](Playing-bots).

How our lists were built, and the criteria every word was judged against, is written up on the
[dictionary project's wiki](https://github.com/robmar-net/literaki-slownik/wiki). The licence terms
are on the [Licenses](Licenses) page.

## Clock

A table may have a clock or not. If it does, each player gets a budget for the whole game, and the
clock counts it down only during their own turns. A player who runs out of time drops out of the
game and cannot win it — their points stay, but they can no longer win.

Longer clocks add a separate limit on a single move, independent of the budget. The variants and
their times are shown when you set up a table and in Help, under the topic "Clock" — they are always
up to date there.

## How a game ends, and the final score

A game ends in one of three ways:

1. **somebody goes out** — plays away every tile on their rack once the bag is empty;
2. **silence** — every player still in the game has passed twice in a row;
3. **one player is left** — everybody else has resigned or had their flag fall.

Then the final score is settled:

- everybody **subtracts** the value of the tiles left on their own rack;
- whoever went out **adds** the total of everybody else's remaining tiles.

Running out of time is not a pass and does not count towards the silence rule. A player whose
**flag has fallen** cannot win the game, and neither can one who **resigned** — even if they were
ahead.

---

New here? [Start page](English). Something here disagrees with what the game does?
[Tell us](https://github.com/robmar-net/literaki/issues/new/choose) — a rules page can be wrong too.
