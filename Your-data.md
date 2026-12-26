# Your data

← [Start](English)

You can play without an account. What is kept either way:

- **the name you type** and a player id — kept in your own browser (`localStorage`); the name also
  reaches the server when you sit down, and stays on your player row;
- **the table state and the chat** — on the server; the state goes with the table, but **finished games stay on the
  server** so that the players who played them can review them; the chat is deleted **7 days** after
  the game ends;
- **with the language-model provider — only at a table where the host turned bot conversation on:**
  that table's chat messages and the game state the conversation needs are sent to our gateway, and from it to models in the AWS Bedrock service in European Union
  regions. Conversations with Brynhildr and with other bot characters that speak with a Claude model go
  through our gateway to Anthropic instead, when everyone whose messages are sent has given the bot-conversation consent and confirmed
  being an adult in a supported region; Anthropic may keep what it receives for a limited time and
  may process it outside the European Economic Area, including in the United States, protected by
  the standard contractual clauses approved by the European Commission; it may not train its models on it.
  For each player at that table who is signed in to an account, the record of their earlier finished
  games against the same bot character is sent too: dates, scores, results and the names of the
  other players in those games; games a player has removed from their list are left out. Your e-mail
  address, password, identifier and IP address are not sent;
- **Brynhildr's memories, searched by meaning:** each excerpt of her memories (public places and
  private conversations) is sent once, without its author's login, through our gateway to an
  embedding model on AWS Bedrock in the European Union (Frankfurt), and only when its author — for a
  private conversation, every person on that memory's list — has bot conversations on and has
  accepted the current terms. A numeric representation of its meaning (about 1 KB) is kept beside the
  excerpt and is deleted with it. Before her thought, at most 2 KB of the latest messages that
  prompted it are sent there under the same conditions;
- your **right to return** to a table expires after **48 hours**; abandoned tables are swept after
  **seven days** (with a notification 12, 4 and 1 hour before);
- **server logs** — not shipped anywhere; the host (fly.io) keeps them searchable for **7 days** and
  states no longer retention;
- **a daily copy of all the server's data** — only for restoring the server after a failure, deleted
  after **45 days**; what was deleted in the game can remain in those copies for up to 45 days.

**An account adds, on the server:**

- **your address, and never as an address.** It is kept folded — HMAC-SHA-256 under a key this
  server holds — so a database that leaked would leak no addresses. Confirming an address, and
  sending the letter that gets you back in when you have forgotten your password, both work off that
  fold;
- **your login**, which is the name you play under;
- **your password as a hash**, never the password itself;
- **your photograph**, if you added one;
- the language you read in, and when the account was made and last used;
- **what Żubr knows about how you play** — when you play on your account at a table with Żubr, the
  server records observations of your moves (how long you think, how many tiles you lay, how often
  you exchange or pass, how long your words are), also from games only the players may watch. Żubr
  uses them to choose its moves; only you see them, on Żubr's card. They are kept while the account
  exists; removing a game from your list removes its observations, and turning bot chat off does not;
- **private messages and notes about other players** — kept until you delete them; **they are not
  end-to-end encrypted**, so the operator and the host are technically able to read them.

Staying signed in on a device lasts **30 days** from the last time you used it. **Sign out** erases
what this browser was keeping — the session, the id, the name, and your saved games.

**Remove the photo** takes a photograph off the server whenever you want. **There is no button that
deletes a whole account**; if that is what you want, write to me — the addresses are under [Contact](Contact).

**This is a summary.** The full list — the start-page chat, learning and training, reports and the
bots' memory too — is in the **Terms of use**, sections 8 and 9, and the legal bases and your rights,
including a complaint to the data protection authority, are in section 10 (the link at the very bottom of the
app's start page). Where this page and they disagree, the Terms bind.

### Your photo

Two things about the file itself:

- **The circle is how it is drawn, not how it is kept.** What leaves your browser is the square the
  circle sits in, corners and all, and every screen rounds it off afterwards. The picture also has
  an address of its own, and anybody who has seen your face has that address.
- It is kept **on the server**, with the account — not in this browser. That is the other way round
  from your saved games, which the app calls *kept on this device*. It is stored as a 256 × 256
  image, and the server accepts no other size.
