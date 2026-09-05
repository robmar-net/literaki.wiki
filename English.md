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
waiting room, and only the host sees it. There are three:

- **Jagienka** — *"Still learning — misses a lot and keeps its words short."*
- **Brynhildr** — *"Plays common words and misses something now and then."*
- **Grażyna** — *"Knows the whole word list and plays the best move."*

A few things worth knowing:

- **A bot only plays with auto-validation.** It does not play the challenge window and cannot be
  seated at a challenge table — the waiting room says so where the button would be.
- **Somebody at the table has to be a person.** A table of nothing but bots will not start.
- **It plays the same game you do** — the same connection, the same rules, the same clock. It sees
  nothing a player cannot.
- **If a bot goes quiet, its turn passes rather than its seat.** After a minute without a move the
  server passes for it; the bot stays in the game and keeps its score.

### How many points they score

Mean score at a two-player Polish table, 200 games per row (2026-09-05). The row is who scores, the
column is who they are up against:

| | vs Jagienka | vs Brynhildr | vs Grażyna |
|---|---|---|---|
| **Jagienka** | 288 | 256 | 240 |
| **Brynhildr** | 393 | 359 | 342 |
| **Grażyna** | 480 | 442 | 433 |

**A level has no single average** — Jagienka scores 288 against herself and 240 against Grażyna,
because a stronger opponent takes the board and the tiles she needed. Who wins: Brynhildr beats
Jagienka **98 times in 100**, Grażyna beats Jagienka **100 in 100** and Brynhildr **86 in 100**.

> [!NOTE]
> These are bots against bots — **nobody has measured a bot against a person.** A player's score
> sits somewhere between these rows. Bots are new and the details will still move.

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
