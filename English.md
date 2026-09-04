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
