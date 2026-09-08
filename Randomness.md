# How the tiles are drawn

Tiles are not picked as the game goes along. **The whole deal is settled before the first tile
falls**, and the server announces that publicly before it has seen a single move. After the game it
shows the numbers it computed the deal from — and anyone can then check that nothing was swapped in
between.

This page says exactly where the randomness comes from, what formula produces the deal, and how to
check a game yourself.

## What you see in the game

**During the game**, on the table card, there is **"Commitment for this deal"** — 64 characters. It
is the [SHA-256](https://en.wikipedia.org/wiki/SHA-2) digest of the numbers the deal came out of,
and the server published it **before it dealt a single tile**. Copy it if you mean to check: it is
the only copy that is really yours.

**After the game**, on the result screen, there is **"Proof that the deal was fixed before it was
dealt"**. The server reveals the **material** there — the starting numbers — and **your own browser**
hashes it and compares it with the commitment. "It checks out" is the browser's answer, not our
claim.

This is a [commitment scheme](https://en.wikipedia.org/wiki/Commitment_scheme): a sealed envelope,
announced before the deal and opened after it.

## Where the randomness comes from

Three ingredients, and **no single party owns them all**:

| ingredient | how much | from where |
|---|---|---|
| the server's secret | 32 bytes | the system's cryptographic generator, drawn **when the table is created** — before the first player seed arrives |
| a player seed | 16 bytes **from every seat** | your browser, [`crypto.getRandomValues`](https://developer.mozilla.org/en-US/docs/Web/API/Crypto/getRandomValues), fresh every time you sit down |
| the table identifier | 16 bytes | the table's UUID |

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

On an exchange **you draw first and the handed-in tiles go back to the end of the bag afterwards** —
so you cannot draw back the tile you have just given up.

**Nothing but the material goes in.** No clock, no address, no order of clicks: the same bytes give
exactly the same sequence of tiles, tile for tile.

## Checking a game yourself

The browser does the arithmetic for you, but you do not have to take its word:

1. **During the game**, copy the commitment from the table card (64 characters).
2. **After the game**, copy "Material, revealed at the end".
3. Hash it yourself — in a terminal on macOS or Linux:

```
echo -n MATERIAL | xxd -r -p | shasum -a 256
```

The result must be identical to the commitment from step 1. If it is, the deal cannot have been
picked to suit the result: it was settled before anybody had seen a single tile.

## What this does **not** prove

It is better to know where the proof stops:

- **That the commitment at the end is the one that was there at the start.** Nothing checks that
  except your own copy — which is why the app asks you to make one.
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
