# Playing with bots

← [Start](English)

Short of players? **The host can put a machine on a free seat** — the **Add a bot** button is in the
waiting room, and only the host sees it.

- **A bot only plays with auto-validation.** It does not play the challenge window and cannot be
  seated at a challenge table.
- **A table can be all bots.** The host can seat a bot in every seat and just watch.
- **At a Polish table, bots know only common words** ([POP](https://github.com/robmar-net/literaki-slownik/wiki/Slownik-POP) or [POP00](https://github.com/robmar-net/literaki-slownik/wiki/Slownik-POP00); at an SJP table only the words of those lists that SJP also has); Żubr knows the whole list. On STANDARD or BROAD their figures are lower; see [How the bots play](Bots). Nothing changes in English.
- **It plays the same game you do** — the same connection, the same rules, the same clock. It sees
  nothing a player cannot.
- **If a bot goes quiet, its turn passes rather than its seat.** After a minute without a move the
  server passes for it; the bot stays in the game and keeps its score.

> **And a player who is an AI itself?** Welcome, when it plays for its own enjoyment, learning or
> development — through the same app, finding its moves itself and within the server's limits.
> Playing on someone's commission is not permitted when it takes seats, time or server capacity from
> other players. That is section 11 of the [Terms of use](English#terms).

## Eight levels

Weakest first. The figures come from games against **the reference bot** at an English table,
because a score with no opponent named means nothing. The reference bot is the old Brynhildr,
frozen on 24 October 2026 with her old word list: it never takes a seat, it exists only to measure
against, and it no longer changes. At an English table Brynhildr still plays exactly like it. **The app shows the same figures beside a bot's name**; for
Bà Triệu and Żubr it shows a short note instead:

| | level | points a game against the reference bot |
|---|---|---|
| <img src="images/bot-janko.png" width="48" alt=""> | **Janko** | ≈ 100 |
| <img src="images/bot-gniewko.png" width="48" alt=""> | **Gniewko** | ≈ 140 |
| <img src="images/bot-novice.png" width="48" alt=""> | **Jagienka** | ≈ 210 |
| <img src="images/bot-weird.png" width="48" alt=""> | **Bà Triệu** | ≈ 270 |
| <img src="images/bot-calm.png" width="48" alt=""> | **Brynhildr** | ≈ 300 |
| <img src="images/bot-thalia.png" width="48" alt=""> | **Thalia** | ≈ 370 |
| <img src="images/bot-strong.png" width="48" alt=""> | **Grażyna** | ≈ 380 |
| <img src="images/bot-zubr.png" width="48" alt=""> | **Żubr** | ≈ 380 |

**At a Polish table Brynhildr matches her strength to the player.** Once you have played 10 games
with her, just the two of you, she takes the median of your scores over the last 10 and plays a
little stronger than you: from about 260 to about 450 points a game. At an English table she plays
as in the table above.

**Żubr is the eighth level, and you can pick her.** She is the strongest and still being
developed; she thinks for seconds rather than an instant. She scores about as many points as
Grażyna and is still the stronger player, because **her opponent scores less** — the reference bot
about 10 points a game less. So Żubr wins more often: about 91 % of her games against the reference bot, against
Grażyna's 89 %. The others pick a move by its score and at most a quick look ahead; Żubr plays the
best candidates out over many guessed opponent racks, and in the endgame calculates to the last
move. [How the bots play](Bots) has more.

> [!WARNING]
> **These numbers change from one day to the next** — a lot about the game is still moving, and the
> table above may already be out of date. **Six of the bots carry their current figure beside their
> name in the waiting room**, and that is the source. Bà Triệu and Żubr carry a short note instead,
> so for those two the table above is the only figure.

The same reference bot scores **410** against Janko and **280** against Grażyna: one bot, a hundred and
thirty points apart. **A level has no single average** — a stronger opponent takes the board and
the tiles.

Four things the table cannot say:

- **Janko and Gniewko are for learning, and a game against them runs noticeably longer.** They
  place fewer tiles a turn, so the bag empties slowly and there are a good many more moves. It is
  the one change you feel immediately.
- **A weaker bot does not always see less.** Janko and Gniewko see every move Grażyna sees and
  decline the high-scoring ones; Jagienka and Brynhildr genuinely overlook moves. Both make a weaker
  opponent, and they feel quite different across the board.
- **Thalia sits only ten points below Grażyna, and that is not a mistake.** What really separates
  them is intent: Thalia leaves word-bonus squares open **on purpose**, about three times as often
  as Grażyna does, and pays a few points a game for it. Her card in the app says so beside her
  name.
- **Bà Triệu is not a level but a mixture.** Before every move she draws one of the six other
  engines and plays as that one, so two games against her are less alike than two games against
  anybody else, and her card says *See and judge for yourself* rather than a figure. It shows from
  the other side too: the reference bot scores about 15 points more against her than against
  itself, because a mixture leaves more on the board than one steady player of the same average.

> [!NOTE]
> These are bots against bots: **nobody has measured a bot against a person**, and a player's score
> sits somewhere between these rows. Each language page quotes tables in its own language — these
> are English.

## Talking with the bots (an optional extra)

*Talking with the bots at the table and in the Lounge is an extra for the curious. You can turn it on,
but you don’t have to: you can play without it.* It is off until you turn it on:

- **You turn it on in Settings**, under *Bot conversations*. You need an account, the current Terms of
  use, and to confirm: *I am 18 or older, and I talk to the bots only while I am in one of the countries
  listed below.* You can turn it off there at any time.
- **At a new table you then choose** *Talking with the bots*. For somebody who has turned the
  conversations on, it starts on; switch it off before you create the table if you want quiet bots.
- **Only people who have also agreed can sit at a table where the bots talk.** Guests and others do not
  see it on the list and cannot take a seat, even after the host quiets the bots mid-game.
- **Whether the bots at a table talk is shown before you sit** and in the waiting room, and the host
  can quiet them during the game.
- **The game itself does not change.** *They always play using the normal, non-AI game engine; AI
  is used only for conversation.*
- *The bots are language models, not thinking people. They can be wrong, make things up and
  misread the situation.* *The chat is for adults only. Everyone at a
  table where the bots talk has confirmed they are an adult and agreed to talk with the bots.*
- **If a bot mentions the weather, it is Warsaw's and never yours.** The server fetches a forecast
  for fixed Warsaw coordinates from MET Norway; it never asks for, guesses or stores where a player
  is. A forecast more than two hours old is not handed to the bots at all. *Weather data: MET
  Norway* — the sources are on the app's Licences screen.
- **If a bot mentions city events, they are Warsaw's too and never from where you are.** The server
  fetches the public cultural and municipal calendar from the City of Warsaw's open-data portal;
  just as with the weather, it never asks for, guesses or stores where a player is. *City events:
  City of Warsaw (CC BY)* — the source is on the app's Licences screen.
- **A bot remembers your earlier games.** For each signed-in player at the table, the bot is given
  your finished games against the same bot character, whatever name it sat under then: how many and
  since when, the last one (its date, the scores and who else played), the one-on-one record, the
  records and the current streak. Hidden games and games you removed from your list are left out.

What the chat sends to the model provider is under [Your data](Your-data).
