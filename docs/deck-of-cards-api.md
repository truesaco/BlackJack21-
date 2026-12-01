# Deck of Cards API: research notes

Research for a future Blackjack game used to try out different Blackjack strategies.
Nothing is built yet. This file covers what the API does, how each endpoint works,
and what that means for a Blackjack strategy tester.

- **Website / docs:** https://deckofcardsapi.com/
- **Source code (open source, Python/Django):** https://github.com/crobertsbmw/deckofcards
- **Community OpenAPI spec (unofficial):** https://gist.github.com/chrismahoney/9b7dbfb7aef62baec5019466afaa07d3
- **Researched:** 2026-12-01

---

## 1. Summary

| Item | Detail |
|---|---|
| Cost | Free |
| Auth | None. No API key, no sign-up |
| Base URL | `https://deckofcardsapi.com/api/deck/` |
| Methods | GET (parameters can also be sent as POST) |
| Format | JSON |
| CORS | Enabled, so a browser page can call it directly (per [Reqistry](https://reqistry.dev/apis/deck-of-cards)) |
| Rate limit | None documented. Be polite anyway |
| Deck lifetime | A deck is deleted after **2 weeks with no activity** |
| Multi-deck shoes | Yes, `deck_count=N` (Blackjack usually uses 6) |
| Card images | PNG and SVG for every card, plus a card back |

The server keeps the state of each deck. You get a `deck_id` when you create a deck,
and you pass it on every later call.

---

## 2. Card format

Every card is returned like this:

```json
{
  "code": "6H",
  "image": "https://deckofcardsapi.com/static/img/6H.png",
  "images": {
    "svg": "https://deckofcardsapi.com/static/img/6H.svg",
    "png": "https://deckofcardsapi.com/static/img/6H.png"
  },
  "value": "6",
  "suit": "HEARTS"
}
```

**`code`** is two characters, not case-sensitive:

| Position | Values |
|---|---|
| 1st: rank | `A`, `2`–`9`, **`0` = ten**, `J`, `Q`, `K` |
| 2nd: suit | `S` spades, `D` diamonds, `C` clubs, `H` hearts |

Examples: `AS` = ace of spades, `0D` = ten of diamonds, `KH` = king of hearts.

**`value`** is a string: `"ACE"`, `"2"` … `"10"`, `"JACK"`, `"QUEEN"`, `"KING"`.
**`suit`** is `"SPADES"`, `"DIAMONDS"`, `"CLUBS"` or `"HEARTS"`.

Jokers (only if `jokers_enabled=true`) use the codes `X1` and `X2`. Blackjack doesn't use them.

Card back image: `https://deckofcardsapi.com/static/img/back.png`

---

## 3. Endpoints

`<<deck_id>>` below means the id returned when the deck was created.

### 3.1 Create and shuffle a deck (or a shoe)

```
GET https://deckofcardsapi.com/api/deck/new/shuffle/?deck_count=6
```

| Parameter | Meaning |
|---|---|
| `deck_count` | Number of 52-card decks combined. Default `1` |
| `cards` | Optional: build a partial deck from a comma-separated list of codes |
| `jokers_enabled` | `true` adds two jokers |

```json
{ "success": true, "deck_id": "3p40paa87x90", "shuffled": true, "remaining": 312 }
```

### 3.2 New unshuffled deck

```
GET https://deckofcardsapi.com/api/deck/new/
```

Cards come in order: spades A→K, then diamonds, clubs, hearts. `"shuffled": false`.

### 3.3 Partial deck

```
GET https://deckofcardsapi.com/api/deck/new/shuffle/?cards=AS,2S,KS,AD,2D,KD
```

Only the listed cards. **Useful for testing:** you can set up exact situations such as
a dealer showing a 6, or a pair of 8s to test splitting.

### 3.4 Draw cards

```
GET https://deckofcardsapi.com/api/deck/<<deck_id>>/draw/?count=2
```

```json
{
  "success": true,
  "deck_id": "kxozasf3edqu",
  "cards": [ { "code": "6H", "value": "6", "suit": "HEARTS", ... },
             { "code": "5S", "value": "5", "suit": "SPADES", ... } ],
  "remaining": 50
}
```

Tip: use `new` in place of the deck id to create a shuffled deck and draw in one request:
`/api/deck/new/draw/?count=2`.

### 3.5 Reshuffle an existing deck

```
GET https://deckofcardsapi.com/api/deck/<<deck_id>>/shuffle/
GET https://deckofcardsapi.com/api/deck/<<deck_id>>/shuffle/?remaining=true
```

- Without `remaining`: puts **every** card back (drawn cards and piles too) and shuffles.
  It remembers how many decks the shoe has.
- With `remaining=true`: shuffles only the cards still in the deck. Drawn cards and piles
  are left alone.

### 3.6 Piles (named groups of drawn cards)

Piles are created as soon as you add a card to a new name. They could hold a player's hand,
the dealer's hand or a discard tray.

```
GET /api/deck/<<deck_id>>/pile/<<pile_name>>/add/?cards=AS,2S
GET /api/deck/<<deck_id>>/pile/<<pile_name>>/shuffle/
GET /api/deck/<<deck_id>>/pile/<<pile_name>>/list/
GET /api/deck/<<deck_id>>/pile/<<pile_name>>/draw/?cards=AS
GET /api/deck/<<deck_id>>/pile/<<pile_name>>/draw/?count=2
GET /api/deck/<<deck_id>>/pile/<<pile_name>>/draw/bottom/
GET /api/deck/<<deck_id>>/pile/<<pile_name>>/draw/random/
```

- A card has to be drawn from the deck before it can go into a pile.
- Draw from a pile takes from the top by default (it's a stack). `bottom` and `random` also accept `count`.
- `list` shows the cards in the named pile and only the counts for the other piles.

> **⚠️ Important for Blackjack:** the docs say pile endpoints **do not work with multiple decks**.
> A 6-deck shoe can't use piles, so hands and the discard tray have to be tracked in your own code.

### 3.7 Return cards to the deck

```
GET /api/deck/<<deck_id>>/return/
GET /api/deck/<<deck_id>>/return/?cards=AS,2S
GET /api/deck/<<deck_id>>/pile/<<pile_name>>/return/
GET /api/deck/<<deck_id>>/pile/<<pile_name>>/return/?cards=AS,2S
```

Puts drawn cards (or a pile's cards) back in the main deck. Does not shuffle by itself.

---

## 4. Endpoint cheat sheet

| What you want | Call |
|---|---|
| New shuffled 6-deck shoe | `/api/deck/new/shuffle/?deck_count=6` |
| Deal N cards | `/api/deck/{id}/draw/?count=N` |
| Cards left in the shoe | `remaining` in any response |
| Shuffle the whole shoe again | `/api/deck/{id}/shuffle/` |
| Shuffle only undealt cards | `/api/deck/{id}/shuffle/?remaining=true` |
| Rigged test deck | `/api/deck/new/shuffle/?cards=...` |
| Put cards back | `/api/deck/{id}/return/` |
| Card back image | `/static/img/back.png` |

---

## 5. What this means for a Blackjack strategy tester

### 5.1 Card values

The API does not know Blackjack values. Convert `value` yourself:

| `value` | Blackjack points |
|---|---|
| `"2"`–`"10"` | Face number |
| `"JACK"`, `"QUEEN"`, `"KING"` | 10 |
| `"ACE"` | 1 or 11 (soft/hard hands) |

```js
function points(card) {
  if (card.value === "ACE") return 11;          // count down to 1 when the hand busts
  if (["JACK", "QUEEN", "KING"].includes(card.value)) return 10;
  return Number(card.value);
}
```

For card counting (Hi-Lo, for example), map ranks to counts the same way:
2–6 = +1, 7–9 = 0, 10/J/Q/K/A = −1.

### 5.2 Shoe and penetration

- Create the shoe with `deck_count=6` (or 1, 2, 8 to compare game rules).
- Use `remaining` to decide when to reshuffle. Casinos use a "cut card", for example reshuffle
  when about 75% of the shoe has been dealt (`remaining < 78` for 6 decks).
- Reshuffle with `/shuffle/` (no `remaining`), which brings all dealt cards back.
- Penetration affects card counting results a lot, so make it a setting.

### 5.3 Hands are tracked in your code

Because piles don't work with multi-deck shoes, keep the player's hands (including splits),
the dealer's hand and the discard count in your program, not on the server.

### 5.4 Speed: interactive play vs. simulations

Every API call is a network request (often 100 ms or more). That's fine when **you** are playing
hands, but far too slow to test a strategy over 100,000+ hands.

Suggested approach for the future build:

1. **Interactive mode:** use the API to deal and show the card images.
2. **Simulation mode:** shuffle a shoe locally in code (same `code`/`value`/`suit` format so the
   game logic is shared), and run thousands of hands per second without network calls.
3. Optional: draw a whole shoe in one call (`draw/?count=312`) and deal from that list locally.
   This is one request per shoe instead of one per card. *Not tested yet; confirm the API accepts
   a count that large.*

Also keep in mind:
- The API's shuffle randomness isn't documented, so for serious statistics a local shuffle you
  control (with a seed you can repeat) is better.
- There's no uptime guarantee; this is a free hobby project. The source is open, so it can be
  self-hosted if needed.
- Store the `deck_id` if a game should resume later; idle decks expire after 2 weeks.

### 5.5 Strategies the future game could compare

- Basic strategy (the hit/stand/double/split chart)
- Hi-Lo card counting with bet spreads
- Simple rules such as "never bust" (stand on 12+) or "mimic the dealer" (hit to 17)
- Rule variations: dealer hits/stands on soft 17, 3:2 vs 6:5 payout, number of decks,
  double after split, surrender

---

## 6. Example session (one round, 6-deck shoe)

```text
1. GET /api/deck/new/shuffle/?deck_count=6     -> deck_id = "abc123", remaining 312
2. GET /api/deck/abc123/draw/?count=4          -> player: cards 1 and 3, dealer: cards 2 and 4
3. Player hits: GET /api/deck/abc123/draw/?count=1
4. Dealer plays: draw/?count=1 until 17 or more
5. Settle bets in code. If remaining < 78: GET /api/deck/abc123/shuffle/
```

---

## 7. Open questions to check when building

- [ ] Largest `count` allowed in one draw (can we draw all 312 cards at once?)
- [ ] Exact error response for a bad or expired `deck_id` (expected: `"success": false` plus an `error` message)
- [ ] Real response time from where the game will run
- [ ] Whether the 10's `code` is always `0` (docs say yes, e.g. `0H`) while `value` is `"10"`

> Note: the API could not be called live during this research (the research environment's network
> blocks the host). Everything above comes from the official documentation page and the project's
> GitHub repository.
