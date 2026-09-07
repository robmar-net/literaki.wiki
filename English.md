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
2. Set the table up — five things, all on one screen:
   - **Language** of the game: polski, english, español or українська;
   - **Word checking**: *Auto-validation* or *Challenge* — [what these mean](Rules#checking);
   - **Seats**: 2, 3 or 4;
   - **Clock**: *No clock*, *Fast* (5 min + 10 s), *One hour* (1 h), *Correspondence* (24 h) or
     *Custom*. It is a budget for the **whole game**, per player — not per move;
   - **Your name** — that is all, there is no account.
3. Click **Create the table** and send the link to your friends. Whoever opens it takes a seat.

Games in progress are listed on the home page, and you can **watch** one without sitting down at it.
There is also a **Notifications** switch: the browser will tell you when it is your turn, when
somebody sits down, when a game starts, and when a flag falls.

📖 **[Rules](Rules)** — colours, multipliers, bingo, exchanging and how a game ends.

![A game in progress](images/game-en.png)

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

Weakest first. Measured 2026-09-07 at a two-player Polish table:

| level | points a game | moves a game | against Grażyna |
|---|---|---|---|
| **Janko** | 149 | 64 | 86 |
| **Gniewko** | 197 | 48 | 129 |
| **Jagienka** | 281 | 35 | 234 |
| **Brynhildr** | 364 | 27 | 337 |
| **Thalia** | 431 | 23 | 406 |
| **Grażyna** | 433 | 23 | 433 |

**A level has no single average**, which is what the last column is for: "points a game" is the
level against itself, "against Grażyna" is the same bot sitting opposite the strongest one. It works
the other way too — Grażyna scores 433 against herself and **583** against Janko, because a weaker
opponent leaves her the board and the tiles. Who wins: Grażyna beats Thalia **60 times in 100**,
Brynhildr **87 in 100**, and Jagienka and below practically always.

Three things the table cannot say:

- **Janko and Gniewko are for learning, and a game against them lasts two to three times longer** —
  64 and 48 moves against 23. They place fewer tiles a turn, so the bag empties slowly. It is the
  one change you feel immediately.
- **A weaker bot is not a bot that sees less.** It sees every move Grażyna sees; what it will not do
  is play the highest-scoring one. A bot tuned to genuinely "miss more" ends up playing the *worst*
  legal move it can find, which reads as broken rather than as a beginner.
- **Thalia is not a weaker Grażyna.** She has exactly the same machinery underneath and gives up
  about two points a game **on purpose**, to open premium squares the other players can reach: she
  does it on **20%** of her turns against Grażyna's 7%. She is there to make the board interesting.

> [!NOTE]
> **Every bot carries its current figure beside its name in the waiting room** — that is the source,
> and the table above is a copy taken on one day. These are bots against bots: **nobody has measured
> a bot against a person**, and a player's score sits somewhere between these rows. The measurement
> is a Polish table, and on another language — Janko and Gniewko especially — the numbers differ.

## Languages

| | |
|---|---|
| **Interface** — 6 | polski · english · українська · français · deutsch · español |
| **Game** — tiles and dictionary — 4 | polski (SJP) · english (ENABLE1) · español (RLA) · українська (spell-uk) |

You choose the interface language for yourself and your browser remembers it. The game language is
set when the table is created and applies to everyone seated at it — it decides the tiles, their
values and the dictionary.

## Your data

There is no account, and nothing to delete. What exists:

- **the name you type** and a player id — kept in your own browser (`localStorage`);
- **the table state and the chat** — on the server, and they **die with the table**;
- your **right to return** to a table expires after **24 hours**; abandoned tables are swept after **48**;
- **server logs** — not shipped anywhere; the host (fly.io) keeps them searchable for **7 days** and
  states no longer retention.

<a id="report"></a>

## Something broken?

Open a ticket: **[Issues](https://github.com/robmar-net/literaki/issues/new/choose)**.
Write in Polish, English, Spanish or Ukrainian — whichever you like.

## Licences

[The game, the word lists and the name](Licenses).

## Contact

[Robert Maron — how to reach me](Contact)

---

*The source code lives in a private repository. This one exists for the wiki and for tickets.*
