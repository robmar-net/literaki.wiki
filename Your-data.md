# Your data

← [Start](English)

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
- your **right to return** to a table expires after **48 hours**; abandoned tables are swept after
  **seven days** (with a notification 12, 4 and 1 hour before);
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
deletes a whole account**; if that is what you want, write to me — the addresses are under [Contact](Contact).

### Your photo

Two things about the file itself:

- **The circle is how it is drawn, not how it is kept.** What leaves your browser is the square the
  circle sits in, corners and all, and every screen rounds it off afterwards. The picture also has
  an address of its own, and anybody who has seen your face has that address.
- It is kept **on the server**, with the account — not in this browser. That is the other way round
  from your saved games, which the app calls *kept on this device*. It is stored as a 256 × 256
  image, and the server accepts no other size.
