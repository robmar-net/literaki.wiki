# Literaki

🛠️ **[How we build it](How-we-build)** — how this application is written, with AI coding agents

> [!WARNING]
> **Work in progress.** Literaki is still being built: things may break and the look
> will still change. Sorry about that — and thank you for your patience.

A crossword word game where the bonus is carried by the **colour of the square, not the letter** —
and what counts is whether your tile's colour **matches** the square's. Two to four players, a chess
clock, four playable languages. **No account needed.**

### ▶ [Play](https://literakilounge.com)

![Home page](images/home-en.png)

## Getting started

1. Open **[literakilounge.com](https://literakilounge.com)** and click **New table** (on a phone: on the **Tables** tab).
2. Set it up. Every option explains itself on the screen, and the form opens where your last table
   left it.

   - **Language** — what *this server* plays, which it asks the server rather than deciding itself:
     polski, english, español and українська today. The language's **dictionary** is written under
     the list — it is not a choice of its own, because each language has exactly one.
   - **Table name** — *Optional — shown on the lists and during the game.* A counter beside the field
     shows how many of its 32 characters are used.
   - **Seats** — two, three or four.
   - **Clock** — *Fast*, *One hour*, *Correspondence*, *Three-day*, *Week-long*, *No clock* or
     *Custom*, in that order, and each with its budget written beside it. Under the list one sentence
     says what the chosen one means, for example *1 h for the whole game, per player.*
     *Three-day* and *Week-long* give each player 3 or 7 days for the whole game, but a single move
     has a time limit too: miss it and you lose on time, exactly as when a budget runs out.
     On your own turn your clock counts down to that limit whenever it comes before the end
     of the whole budget.
     *Custom* is whole minutes, from one minute to twenty-four hours.
   - **Word checking** — *Auto-validation* or *Challenge*. What each one does to a game is on the
     [rules page](Rules#checking).
   - **Your name** — and it is not there if you are signed in: you play under your login.

3. **Who may join.** *By invitation only*: the table is on no list, you send the link or a
   six-character code, and you start the game yourself. *Open to anybody*: the table goes on the
   start page and the game starts by itself once every seat is taken.
4. **Who can watch** — a different question from the one above, and about the *game* rather than the
   room. *Anyone can watch*: once play starts the game is on the start page and anybody may open it.
   *Only the players at the table* makes it a **hidden game** — it is on no list, the server turns
   away anybody who holds no seat at it, and the start page says only **how many** such games are
   being played. The waiting room repeats it before the first tile: *Nobody outside this table will
   be able to watch the game.*
5. **Create the table** — you land straight in the waiting room, with the link, the code and
   **Copy the link** ready to send.

**Which way in to use.** If you know the person has an account here, **invite them by name** — the
signed-in host's **Invite a player** box in the waiting room: type the name, pick it from the list,
invite, and nothing outside the app is needed. If you do not know that, the **link** or the
**six-character code** is still the one to send, because a name that names nobody here reaches
nobody. Either way no seat is held: the invitation shows up under **Invitations** on their start
page, and they **arrive only once they accept**.

![Setting up a table](images/create-en.png)

**You do not need an account**; with one, your games come back to you on another device.

The home page lists games in progress — you can **watch** one without sitting down — and tables
waiting for players — both lists are folded, and you open one by its heading, which carries a
count.

In the top-right corner of the home page there is a **gear**, the same one the board screen has,
and behind it is everything about this browser: the **interface language**, the **board's look**,
the **Notifications** switch — the browser will tell you when it is your turn, when somebody sits
down, when somebody invites you to a game, when a game starts, and when a flag falls — and
**Account**: signing in, registering, recovering a password and your photograph.

📖 **[Rules](Rules)** — colours, multipliers, bingo, exchanging and how a game ends.

## The game screen

![A game in progress](images/game-en.png)

Three regions: the **row above the board**, the **board with your rack and the controls under it**,
and the **column beside the board**. On a phone there is no second column.

### The row above the board

It **follows you down the page**, on this screen alone: the page is taller than a phone window, so a
row that stayed at the top would be gone exactly when you reached the rack.

- **the house** (*Start page*) — the way out, and it costs you nothing: the table stays, and the start page
  lists it.
- **‹** and **›** — *Previous game* and *Next game*: one step into another of your own games without
  going back to the start page. They are drawn only when there is another one to step to; with an
  account those are the games the server still lists as yours, so a game you left open on another
  device is in the ring too.
- **the gear** (*Settings*) — the same one as on the start page.
- **the bookmark mark**, at the far end — the section below.

### Bookmarks: several ideas for one move

The board holds one arrangement at a time, so looking at a second idea means taking the first apart.
**A bookmark is how you keep it**: lay a move out, remember it with one press, lay the next one —
then go back to whichever came out better, and only then commit.

Pressing the mark means **the move is remembered without being played**. Your turn is untouched, the
table is not told, and nothing of it reaches the other players. The mark is a **hollow fold** while
the move in front of you is not one of the ones kept, and a **solid navy one** once it is — the same
navy the review uses to mean *this is the one you picked out*. It reads *Remember this move*.

- The moves stand beside the board under **Bookmarks this turn**, with the number kept; the heading
  is also the way to fold them out of sight.
- Each row carries **the longest word the move makes**, **the square that word starts on**, and
  **what it would score** — counted against the board as it stands now, not the number the button
  showed when you pressed it.
- Rows stand **best first**, and not in the order you kept them in.
- **Press a row and that move goes back on the board.** When it cannot, the row says so before you
  press it: *The squares of this move are no longer free.* or *You no longer have this move's tiles
  on your rack.*
- **Ten a turn** is the ceiling: *Ten bookmarks a turn is the maximum.*
- The list **goes when the turn goes**, exactly as the tiles you had laid out do. The bookmarks
  themselves are kept with the game — in this browser, and on the server so that another device
  finds them.
- 🔴 **A bookmark is yours alone.** It is a move over your own rack, so it would say what you are
  holding; nobody else at the table can read it.

**And after the game they buy you one more thing.** In **Game review**, each of your turns opens
onto the best moves the engine found in that position — by *Points* or by *Strategy*, whichever you
ask for. A move you had bookmarked is marked in that list, **Your bookmark**.

![A bookmark among the ten](images/review-en.png)

And a bookmark the list does not account for is not quietly dropped. Under the ten stands
**Bookmarks that are not among the ten**, and every one of them says which of four things happened,
because they do not mean the same thing:

- *Worse than all ten.*
- *The search did not get that far — it is not among the moves found.* The search is given a budget,
  and a crowded board can outlast it; what came back is then the best of what was found, not the best
  there was.
- *Not a word in the review's dictionary.*
- *This turn was never played.*

### The controls under the board

On a narrow screen **six of the seven controls are marks with no label** — the words appear beside
them only in a wide window. The green **Commit** is the exception and always carries its text. Hence
this list.

![The controls under the board](images/actions-en.png)

In this order, from the left:

| | what it does |
|---|---|
| **Commit** | plays the word you have laid out. ⚠️ **The label is not always that verb**: when the arrangement is not a legal move the button reads *Not a legal move*, and when one of the words is not in the list — *No such word:*, naming it. When all is well it shows the score. |
| **⚑ Challenge** | challenges the previous player's word. It is the only one drawn as an outline rather than filled, and it works only under [word checking](Rules#checking) |
| **⇄ Exchange** | exchanges tiles. You pick the ones to hand in **on the rack**, not by laying them on the board. While the answer is in flight the button shows **…** |
| **⚐ Resign** | gives up this game. A player who resigned cannot win it, even while ahead — see the [rules](Rules) |
| **⇥ Pass** | gives up the turn without playing |
| **↺ Take back** | lifts **the whole arrangement at once** — see below |
| **⚄ Shuffle** | rearranges your rack at random. **It is not a move** — it costs no turn and works when it is not your turn either |

> [!NOTE]
> **Five of them ask before they send anything** — Commit, Challenge, Exchange, Resign and Pass.
> **Take back, Put back and Shuffle ask nothing**, because they send nothing: they change only what
> is in front of you, and you can always undo them.

#### Taking letters off the board: Take back and Put back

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

### The keyboard

Under the controls stands a line naming the keys, and it is there for every player with a seat:
**↑↓←→** *moves the cursor*, **A–Z** *lays a tile*, **Shift + letter** *lays a blank*, **Space**
*turns the direction* — the line says which way it is running now, *across →* or *down ↓* —
**Enter** *commits the move*, **Backspace** *takes the last tile back*, **Esc** *takes the whole move
back*. A whole move can be made without a pointer.

### The column beside the board

- **Bookmarks this turn** — only when there are some, and above everything else.
- **Players** — everybody at the table: the name, **you** beside your own, the score, and the time
  left when the table has a clock. A mark shows whose turn it is, and under the list stands the
  **Last move**: whose it was, the words it made and what it scored. Photographs, where there are
  any, are here too.
- **Move preview** — while there are tiles on the board: every word the move makes, letter by letter,
  with the bonuses and the total. Before you lay anything: *Put tiles on the board to see what they
  score.*
- **Remaining** opens the tiles nobody has seen yet — *The full pool, less what is on the board and
  on your rack.* Under it, the **Move history** and the **Commitment for this deal**, which opens
  the digest the server published before it dealt a single tile — 🎲 **[How the tiles are
  drawn](Randomness)**. **In the bag:** — how many are left to draw — and the table's **Language**
  stand under the board.
- **Chat** — the messages at this table.

## Bots

Short of players? **The host can put a machine on a free seat** — the **Add a bot** button is in the
waiting room, and only the host sees it.

- **A bot only plays with auto-validation.** It does not play the challenge window and cannot be
  seated at a challenge table.
- **A table can be all bots.** The host can seat a bot in every seat and just watch.
- **At a Polish table on the STANDARD or BROAD word list, bots know only common words** ([POP](https://github.com/robmar-net/literaki-slownik/wiki/Slownik-POP) or [POP0](https://github.com/robmar-net/literaki-slownik/wiki/Slownik-POP0)); Żubr knows the whole list. Their figures there are lower; see [How the bots play](Bots). Nothing changes in English.
- **It plays the same game you do** — the same connection, the same rules, the same clock. It sees
  nothing a player cannot.
- **If a bot goes quiet, its turn passes rather than its seat.** After a minute without a move the
  server passes for it; the bot stays in the game and keeps its score.

### Eight levels

Weakest first. The figures come from games against Brynhildr at an English table, because a score
with no opponent named means nothing. **The app shows the same figures beside a bot's name**; for
Bà Triệu and Żubr it shows a short note instead:

| | level | points a game against Brynhildr |
|---|---|---|
| <img src="images/bot-janko.png" width="48" alt=""> | **Janko** | ≈ 100 |
| <img src="images/bot-gniewko.png" width="48" alt=""> | **Gniewko** | ≈ 140 |
| <img src="images/bot-novice.png" width="48" alt=""> | **Jagienka** | ≈ 210 |
| <img src="images/bot-weird.png" width="48" alt=""> | **Bà Triệu** | ≈ 270 |
| <img src="images/bot-calm.png" width="48" alt=""> | **Brynhildr** | ≈ 300 |
| <img src="images/bot-thalia.png" width="48" alt=""> | **Thalia** | ≈ 370 |
| <img src="images/bot-strong.png" width="48" alt=""> | **Grażyna** | ≈ 380 |
| <img src="images/bot-zubr.png" width="48" alt=""> | **Żubr** | ≈ 380 |

**Żubr is the eighth level, and you can pick her.** She is the strongest and still being
developed; she thinks for seconds rather than an instant. She scores about as many points as
Grażyna and is still the stronger player, because **her opponent scores less** — Brynhildr about
10 points a game less. So Żubr wins more often: about 91 % of her games against Brynhildr, against
Grażyna's 89 %. The others pick a move by its score and at most a quick look ahead; Żubr plays the
best candidates out over many guessed opponent racks, and in the endgame calculates to the last
move. [How the bots play](Bots) has more.

> [!WARNING]
> **These numbers change from one day to the next** — a lot about the game is still moving, and the
> table above may already be out of date. **Six of the bots carry their current figure beside their
> name in the waiting room**, and that is the source. Bà Triệu and Żubr carry a short note instead,
> so for those two the table above is the only figure.

The same Brynhildr scores **410** against Janko and **280** against Grażyna: one bot, a hundred and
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
  the other side too: Brynhildr scores about 15 points more against her than against another
  Brynhildr, because a mixture leaves more on the board than one steady player of the same average.

> [!NOTE]
> These are bots against bots: **nobody has measured a bot against a person**, and a player's score
> sits somewhere between these rows. Each language page quotes tables in its own language — these
> are English.

### Bot chat (test)

*An experimental chat with AI bots, unrelated to the game engine or the result of the game.* It is
off by default:

- **You enrol first**, in **Settings**. After that,
  *Talking with the bots* appears when you open a table. *Talking with the bots (AI) is available to
  a signed-in host.*
- **Whether the bots at a table talk is shown before you sit** and in the waiting room, and the host
  can turn it off during the game.
- **The game itself does not change.** *They always play using the normal, non-AI game engine; AI
  is used only for conversation.*
- *The bots are language models, not thinking people. They can be wrong, make things up and
  misread the situation.* *The chat is for adults only. Everyone at the table must know they are
  talking with bots and agree to this mode.*
- **If a bot mentions the weather, it is Warsaw's and never yours.** The server fetches a forecast
  for fixed Warsaw coordinates from MET Norway; it never asks for, guesses or stores where a player
  is. A forecast more than two hours old is not handed to the bots at all. *Weather data: MET
  Norway* — the sources are on the [licences page](Licenses#weather).
- **A bot remembers your earlier games.** For each signed-in player at the table, the bot is given
  your finished games against the same bot character, whatever name it sat under then: how many and
  since when, the last one (its date, the scores and who else played), the one-on-one record, the
  records and the current streak. Hidden games and games you removed from your list are left out.

What the chat sends to the model provider is under [Your data](#your-data).

## Languages

| | |
|---|---|
| **Interface** — 11 | polski · english · українська · français · deutsch · español · italiano · tiếng việt · 日本語 · 한국어 · 简体中文 |
| **Game** — tiles and dictionary — 4 | polski (SJP) · english (ENABLE1) · español (RLA) · українська (spell-uk) |

You choose the interface language for yourself and your browser remembers it. The game language is
set when the table is created and applies to everyone seated at it — it decides the tiles, their
values and the dictionary.

## Where the tiles come from

The deal is settled **before the first tile falls**, and the server announces that before it has
seen a single move. After the game your browser checks it for itself.

🎲 **[How the tiles are drawn](Randomness)** — the formula, the algorithms, and how to check a game
yourself.

## Your photo

A photograph belongs to an **account**; a guest has none. It lives behind the **gear** in the
top-right corner, on the **Account** screen.

**Add a photo** opens your pictures. A circle appears over the one you chose, centred on it, and you
move it and make it smaller — with a finger, with a mouse, or with the arrow keys and the **Size**
slider. The next step draws the cut circle at the size it will really be seen at, and nothing is
sent until you approve it. **Change the photo** and **Remove the photo** sit in the same place,
whenever you want them.

![Cutting the photograph](images/photo-en.png)

🔴 **Everybody at the table sees it** — the people you are playing with, the people watching, and people
with no account of their own. The app says the same thing beside the button: *Other players see this
photo at the table and on your card.* It is worth reading before you upload a face.

Where it turns up:

- the **start page**, in the corner beside your login;
- your **player card**, where it takes the place of the letter tile;
- the **seat strip** beside the board — on a wide screen everybody who has one; on a phone only the
  player whose turn it is, and at four seats not even that, because the chip is too narrow to hold a
  face and a readable name at once;
- the **waiting room** and the **end-of-game screen**.

![A photograph on the seat strip](images/seats-en.png)

Two things about the file itself:

- **The circle is how it is drawn, not how it is kept.** What leaves your browser is the square the
  circle sits in, corners and all, and every screen rounds it off afterwards. The picture also has
  an address of its own, and anybody who has seen your face has that address.
- It is kept **on the server**, with the account — not in this browser. That is the other way round
  from your saved games, which the app calls *kept on this device*. It is stored as a 256 × 256
  image, and the server accepts no other size.

## Your data

You can play without an account, and without one nothing here outlives the table. What exists either
way:

- **the name you type** and a player id — kept in your own browser (`localStorage`); the name also
  reaches the server when you sit down, and stays on your player row;
- **the table state and the chat** — on the server; the state **dies with the table**, and the chat
  is deleted **7 days** after the game ends;
- **with the language-model provider — only at a table where the host turned bot conversation on:**
  that table's chat messages and the game state the conversation needs are sent to the OpenRouter
  service and to the model providers it routes requests to, under a zero-data-retention policy only.
  For each player at that table who is signed in to an account, the record of their earlier finished
  games against the same bot character is sent too: dates, scores, results and the names of the
  other players in those games; games a player has removed from their list are left out. Your e-mail
  address, password, identifier and IP address are not sent;
- your **right to return** to a table expires after **48 hours**; abandoned tables are swept after **72**
  (with a notification 12, 4 and 1 hour before);
- **server logs** — not shipped anywhere; the host (fly.io) keeps them searchable for **7 days** and
  states no longer retention.

**An account adds, on the server:**

- **your address, and never as an address.** It is kept folded — HMAC-SHA-256 under a key this
  server holds — so a database that leaked would leak no addresses. Confirming an address, and
  sending the letter that gets you back in when you have forgotten your password, both work off that
  fold;
- **your login**, which is the name you play under;
- **your password as a hash**, never the password itself;
- **your photograph**, if you added one;
- the language you read in, and when the account was made and last used.

Staying signed in on a device lasts **30 days** from the last time you used it. **Sign out** erases
what this browser was keeping — the session, the id, the name, and your saved games.

**Remove the photo** takes a photograph off the server whenever you want. **There is no button that
deletes a whole account**; if that is what you want, the address below is where to ask.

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
