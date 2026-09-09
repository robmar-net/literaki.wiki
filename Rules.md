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
has no **k** or **w** at all, and the Polish one no **q**, **v** or **x** — a letter its
dictionary does not need has no tile, and cannot be played.

## Word squares

Squares marked **2×** and **3×** multiply the **whole word**, whatever the colours. If one word
covers two 2× squares, the multipliers **compound**: the word is ×4, not ×2.

A square's bonus counts **once** — only in the move that covered it. Later words running through an
occupied square score without it.

## Rack, bag and bingo

- Rack: **7 tiles**, refilled to seven after every move while the bag lasts.
- In the bag at the start: all **100 tiles** from the table above.
- Using your **whole rack** in one move is a **bingo**: **+50 points**, added **after** the word
  multipliers. With a full rack that is seven tiles.

## Exchanging

An exchange is a **move**, not a free skip — it costs your turn exactly as playing a word does. It
has two limits:

- at most **3 exchanges per game**, per player;
- the bag must hold **at least 7 tiles**, or the exchange is unavailable.

<a id="checking"></a>

## Word checking

When you create a table you pick one of two modes, and it applies to everybody at that table.

**Auto-validation** — *a word outside the dictionary cannot be played*. Legality hints are on, so
you can see whether a word will pass before you commit it.

**Challenge** — *the next player may challenge the word*. A wrong challenge costs a turn. Legality
hints are off: the risk runs both ways, as at a table with real tiles.

## The controls under the board

On a narrow screen **five of the six controls are marks with no label** — the words appear beside
them only in a wide window. The green **Commit** is the exception and always carries its text. Hence
this list.

![The controls under the board](images/actions-en.png)

In this order, from the left:

| | what it does |
|---|---|
| **Commit** | plays the word you have laid out. ⚠️ **The label is not always that verb**: when the arrangement is not a legal move the button reads *Not a legal move*, and when one of the words is not in the list — *No such word:*, naming it. When all is well it shows the score. |
| **↺ Take back** | lifts **the whole arrangement at once** — see below |
| **⇄ Exchange** | exchanges tiles. You pick the ones to hand in **on the rack**, not by laying them on the board. While the answer is in flight the button shows **…** |
| **⇥ Pass** | gives up the turn without playing |
| **⚑ Challenge** | challenges the previous player's word. It is the only one drawn as an outline rather than filled, and it works only under [word checking](#checking) |
| **⚄ Shuffle** | rearranges your rack at random. **It is not a move** — it costs no turn and works when it is not your turn either |

> [!NOTE]
> **Four of them ask before they spend the turn** — Commit, Exchange, Pass and Challenge.
> **Take back, Put back and Shuffle ask nothing**, because they send nothing: they change only what
> is in front of you, and you can always undo them.

### Taking letters off the board: Take back and Put back

A tile you have put on the board — until you commit the move — comes off in three ways:

- **tap it** (or click it) and it goes back to the rack. ⚠️ One exception: tapping a **blank** asks
  for its letter again instead of lifting it, because changing a declared letter is commoner than
  giving up on it. To lift a blank, drag it to the rack;
- **drag it** back to the rack — or onto another square, if you only mean to move it;
- **press ↺ Take back** — and that lifts **everything at once**, the whole arrangement.

**After a take-back the same control becomes ↻ Put back**, and one press returns exactly what was
just lifted:

![The control after a take-back](images/restore-en.png)

The offer to put it back disappears when you **lay another tile** or when **anybody at the table
makes a move** — because the board is then no longer the one those tiles were laid against.

⚠️ **None of this reaches tiles already played.** Only your own uncommitted arrangement can be taken
back; a committed move is taken back by nobody.

## How a game ends, and the final score

A game ends in one of two ways:

1. **somebody goes out** — plays away every tile on their rack once the bag is empty;
2. **silence** — every player still in the game has passed twice in a row.

Then the final score is settled:

- everybody **subtracts** the value of the tiles left on their own rack;
- whoever went out **adds** the total of everybody else's remaining tiles.

Running out of time is not a pass and does not count towards the silence rule. A player whose
**flag has fallen** cannot win the game, and neither can one who **resigned** — even if they were
ahead.

---

New here? [Start page](English). Something here disagrees with what the game does?
[Tell us](https://github.com/robmar-net/literaki/issues/new/choose) — a rules page can be wrong too.
