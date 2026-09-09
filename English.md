# Literaki

> [!WARNING]
> **Work in progress.** Literaki is still being built: things may break and the look
> will still change. Sorry about that — and thank you for your patience.

A crossword word game where the bonus is carried by the **colour of the square, not the letter** —
and what counts is whether your tile's colour **matches** the square's. Two to four players, a chess
clock, four playable languages. **No account needed.**

### ▶ [Play](https://literaki.fly.dev)

![Home page](images/home-en.png)

## Getting started

1. Open **[literaki.fly.dev](https://literaki.fly.dev)** and click **New table**.
2. Set the language, the seats, the clock and [word checking](Rules#checking) — every option
   explains itself on the screen, and the settings come back from your last table.
3. Choose **who may join**. *By invitation only*: the table is on no list, you send the link or a
   six-character code, and you start the game yourself. *Open to anybody*: the table goes on the
   home page and the game starts by itself once every seat is taken.
4. **Create the table** — you land straight in the waiting room, with the link and the code to send.

**You do not need an account**; with one, your games come back to you on another device.

The home page lists games in progress — you can **watch** one without sitting down — and tables
waiting for players. There is also a **Notifications** switch: the browser will tell you when it
is your turn, when somebody sits down, when a game starts, and when a flag falls.

📖 **[Rules](Rules)** — colours, multipliers, bingo, exchanging and how a game ends.

![A game in progress](images/game-en.png)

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
| **⚑ Challenge** | challenges the previous player's word. It is the only one drawn as an outline rather than filled, and it works only under [word checking](Rules#checking) |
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

## Bots

Short of players? **The host can put a machine on a free seat** — the **Add a bot** button is in the
waiting room, and only the host sees it.

- **A bot only plays with auto-validation.** It does not play the challenge window and cannot be
  seated at a challenge table — the waiting room says so where the button would be.
- **Somebody at the table has to be a person.** A table of nothing but bots will not start.
- **It plays the same game you do** — the same connection, the same rules, the same clock. It sees
  nothing a player cannot.
- **If a bot goes quiet, its turn passes rather than its seat.** After a minute without a move the
  server passes for it; the bot stays in the game and keeps its score.

### Six levels

Weakest first. These are **the same figures the app shows beside a bot's name** — from games against
Brynhildr, at a Polish table, because a score with no opponent named means nothing:

| level | points a game against Brynhildr |
|---|---|
| **Janko** | ≈ 100 |
| **Gniewko** | ≈ 140 |
| **Jagienka** | ≈ 250 |
| **Brynhildr** | ≈ 360 |
| **Thalia** | ≈ 440 |
| **Grażyna** | ≈ 440 |

> [!WARNING]
> **These numbers change from one day to the next** — a lot about the game is still moving, and the
> table above may already be out of date. **Every bot carries its current figure beside its name in
> the waiting room**, and that is the source.

The same Brynhildr scores **506** against Janko and **333** against Grażyna: one bot, a hundred and
seventy points apart. **A level has no single average** — a stronger opponent takes the board and
the tiles.

Three things the table cannot say:

- **Janko and Gniewko are for learning, and a game against them runs noticeably longer.** They
  place fewer tiles a turn, so the bag empties slowly and there are a good many more moves. It is
  the one change you feel immediately.
- **A weaker bot is not a bot that sees less.** It sees every move Grażyna sees; what it will not do
  is play the highest-scoring one. A bot tuned to genuinely "miss more" ends up playing the *worst*
  legal move it can find, which reads as broken rather than as a beginner.
- **Thalia and Grażyna carry the same figure, and that is not a mistake.** Grażyna is a shade
  stronger, but what really separates them is intent: Thalia leaves word-bonus squares open **on
  purpose**, about three times as often as Grażyna does, and pays a few points a game for it. Her
  card in the app says so beside her name.

> [!NOTE]
> These are bots against bots: **nobody has measured a bot against a person**, and a player's score
> sits somewhere between these rows. The measurement is a Polish table, and on another language —
> Janko and Gniewko especially — the numbers differ.

## Languages

| | |
|---|---|
| **Interface** — 6 | polski · english · українська · français · deutsch · español |
| **Game** — tiles and dictionary — 4 | polski (SJP) · english (ENABLE1) · español (RLA) · українська (spell-uk) |

You choose the interface language for yourself and your browser remembers it. The game language is
set when the table is created and applies to everyone seated at it — it decides the tiles, their
values and the dictionary.

## Where the tiles come from

The deal is settled **before the first tile falls**, and the server announces that before it has
seen a single move. After the game your browser checks it for itself.

🎲 **[How the tiles are drawn](Randomness)** — the formula, the algorithms, and how to check a game
yourself.

## Your data

There is no account, and nothing to delete. What exists:

- **the name you type** and a player id — kept in your own browser (`localStorage`);
- **the table state and the chat** — on the server, and they **die with the table**;
- your **right to return** to a table expires after **24 hours**; abandoned tables are swept after **48**;
- **server logs** — not shipped anywhere; the host (fly.io) keeps them searchable for **7 days** and
  states no longer retention.

<a id="report"></a>

## Tell me what to improve

**The app is still being built and I would like to hear from you** — not only when something
breaks. What gets in the way, what is missing, what is unclear: all of it helps.

Whichever suits you:

- ✉️ **[robmar@architectureofvibes.com](mailto:robmar@architectureofvibes.com)** — the simplest
  one, nothing to sign up for.
- 🐘 **[@robmar on techhub.social](https://techhub.social/@robmar)**
- 🐙 **[An issue on GitHub](https://github.com/robmar-net/literaki/issues/new/choose)** — needs an
  account, but it does not get lost and other players can see it.

Write in Polish, English, Spanish or Ukrainian — whichever you like.

## Licences

[The game, the word lists and the name](Licenses).

## Contact

[Robert Maron — how to reach me](Contact)

---

*The source code lives in a private repository. This one exists for the wiki and for tickets.*
