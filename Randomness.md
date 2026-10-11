# How the tiles are drawn

**The whole random stream a game uses is settled before the first tile is drawn**, and the server
announces that publicly before it has seen a single move. It cannot later change the outcome of a
draw in response to how the game is going.

Which tiles actually come out follows from two things: that stream, and the current state of the
bag — and the bag depends on the players too, because exchanged tiles go back into it. **What is
settled in advance is the stream, not the whole order of the tiles.**

This page says where the randomness comes from, what formula produces the deal, how to check a game
yourself — and what that check does **not** cover.

## What you see in the game

**During the game**, on the table card, there is **"Commitment for this deal"** — 64 characters. It
is the [SHA-256](https://en.wikipedia.org/wiki/SHA-2) digest of the numbers the deal is computed
from, and the server published it **before it dealt a single tile**. Copy it if you mean to check:
it is the only copy that is really yours.

**After the game**, on the result screen, there is **"Proof that the deal was fixed before it was
dealt"**. The server reveals the **material** there — the starting numbers — and **your own browser**
hashes it and compares it with the commitment. "It checks out" is the browser's answer, not our
claim.

This is a [commitment scheme](https://en.wikipedia.org/wiki/Commitment_scheme): a sealed envelope,
announced before the deal and opened after it. ⚠️ **The envelope says what was inside it — it does
not say what the server did with the contents.** That difference matters, and the last section of
this page is about it.

## Where the randomness comes from

The material is built from three kinds of data, and **no single party controls all of them**:

| ingredient | how much | from where |
|---|---|---|
| the server's secret | 32 bytes | the system's cryptographic generator, drawn **when the table is created** — before the first player seed arrives |
| a player seed | 16 bytes **from every seat** | your browser, [`crypto.getRandomValues`](https://developer.mozilla.org/en-US/docs/Web/API/Crypto/getRandomValues), fresh every time you sit down; at a bot's seat — the server |
| the table identifier | 16 bytes | the table's UUID |

**The unpredictability comes from the first two.** The table identifier is not a source of
randomness here — it is predictable and public. It serves as the salt: it separates games from one
another, so two tables that somehow agreed on everything else would still deal differently.

## The formula

The material is those bytes joined in one fixed order — seats ascending:

```
material   = server_secret(32) ‖ seed[0](16) ‖ … ‖ seed[n−1](16) ‖ table_id(16)

commitment = SHA-256(material)                     ← published before the deal
game_seed  = HKDF-SHA-256(material, salt = table_id, label = "literaki-v1", 32 bytes)
generator  = ChaCha8(game_seed)
```

At two seats the material is 80 bytes (160 hex characters), at three 96, at four 112.

The bag starts out **unshuffled**: the copies of each letter one after another, in the same order in
every game. The randomness begins at the draw, and it is a
[Fisher–Yates shuffle](https://en.wikipedia.org/wiki/Fisher%E2%80%93Yates_shuffle):

```
drawing the next tile, with m still in the bag:
    j = (generator.Uint64() >> 32) mod m
    swap bag[j] and bag[m−1]
    the tile drawn = bag[m−1]
```

One 64-bit word of the generator per tile, the top 32 bits, plain modulo. Every later draw in the
game comes from that same generator, one after another.

> [!NOTE]
> **This is not simplified pseudocode.** What is written above is exactly the arithmetic the server
> performs — that is why it is published, so that it can be reproduced byte for byte in another
> language. Which is also why its known weakness is described below rather than rounded off.

**Plain modulo is very slightly uneven, and that is a deliberate choice.** Because 2³² does not
divide evenly by `m`, a few indices come up marginally more often than the rest. The excess is
bounded by **2.2 × 10⁻⁸** — less than one in forty million, over roughly a hundred draws in a whole
game.

A method without that bias exists (rejection sampling) and **we deliberately did not use it**: it is
markedly harder to reproduce byte for byte in another language, and reproducibility is precisely the
property this formula is published for. The rule is **frozen** — changing it would change every game
ever played here.

On an exchange **you draw first and the handed-in tiles go back to the end of the bag afterwards** —
so you cannot draw back the tile you have just given up. That is also why the order of the tiles is
not settled in advance: exchanges change what is in the bag while the game is being played.

**Nothing but the material goes in.** No clock, no address, no order of clicks: the same material
and the same moves give exactly the same sequence of tiles.

## Checking a game yourself

The browser does the arithmetic for you, but you do not have to take its word:

1. **During the game**, copy the commitment from the table card (64 characters).
2. **After the game**, copy "Material, revealed at the end".
3. Hash it yourself — in a terminal on macOS or Linux:

```
echo -n MATERIAL | xxd -r -p | shasum -a 256
```

The result must be identical to the commitment from step 1. That checks one specific thing: **the
material revealed after the game is the same one the server committed to before dealing.**

## What this does **not** prove

It is better to know where the proof stops. Four things, the first the most important:

- 🔴 **That the server actually dealt the tiles from this material, with this algorithm.** The
  commitment establishes that the material did not change; **it does not reconstruct the deal**. A
  server that announced a commitment and then drew tiles from somewhere else would pass this check
  just the same.
  The material **is enough** to replay the whole game from zero, given the move list, and compare it
  with what was actually dealt — but **nothing in the app does that today**. The tool for it is
  planned and does not exist, and until it does, this point stays here.
- **That the commitment at the end is the one that was there at the start.** The browser now
  checks part of this: it pins the first commitment it sees at a table, and reports a later,
  different one as a fault instead of adopting it. The check is narrower than it sounds, and it is
  worth knowing where it stops:
  - what is pinned is **the first one this browser saw**, not the one from the start of the game —
    join at the twentieth move and the twentieth move's commitment is what gets pinned;
  - it lives **in this browser's storage**: clearing site data, signing out, or opening the summary
    on another device leaves nothing to compare against, and the screen then behaves as it did
    before.

  So **your own copy is still the only thing that covers the rest** — which is why the app asks you
  to make one.
- **That the server did not try many secrets before announcing the commitment.** What stops that is
  the ordering: the server's secret is drawn when the table is created, before the first player seed
  arrives, so the server would have to guess bytes that do not exist yet. But **that ordering is in
  the code, not in anything visible in the digest** — and the code is in a private repository.
- **That your own 16 bytes are in the material.** They are, but the browser does not keep them, so
  for now there is nothing to compare against.

We would rather write this down than promise more than the mechanism gives.

## The algorithms

Everything above is standard, publicly described work — nothing of our own:

- **Commitment scheme** — [Wikipedia](https://en.wikipedia.org/wiki/Commitment_scheme)
- **SHA-256** — [Wikipedia](https://en.wikipedia.org/wiki/SHA-2)
- **HKDF**, which stretches the material into the generator's seed —
  [Wikipedia](https://en.wikipedia.org/wiki/HKDF), [RFC 5869](https://datatracker.ietf.org/doc/html/rfc5869)
- **ChaCha** — [Wikipedia](https://en.wikipedia.org/wiki/Salsa20),
  [RFC 8439](https://datatracker.ietf.org/doc/html/rfc8439); we use the ChaCha8 generator from Go's
  standard library — [how it works](https://go.dev/blog/chacha8rand)
- **Fisher–Yates shuffle** —
  [Wikipedia](https://en.wikipedia.org/wiki/Fisher%E2%80%93Yates_shuffle)

---

⬅️ [Start](English) · 📖 [Rules](Rules)
