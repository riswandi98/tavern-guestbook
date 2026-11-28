# Tavern Guestbook

A cozy social corner of [gno.land](https://gno.land): a realm where visitors
sign a shared guestbook, check in once a day to build a streak, and compete
for a stool on the **Regulars Board** — the tavern's top-10 leaderboard.

**Live on the Onyx testnet (Test17):**
https://onyx.testnets.gno.land/r/g192pyukgxhknqqw4etyvl20300vhrlnpdywl0a2/tavern

Realm path: `gno.land/r/g192pyukgxhknqqw4etyvl20300vhrlnpdywl0a2/tavern`

## What it does

- **Guestbook** — anyone can leave a short message (one line, up to 140
  characters). The realm keeps the most recent 50 signatures on display plus
  a counter of every signature ever left.
- **Daily check-in with streaks** — check in once per day (UTC, from the
  block time). Back-to-back days grow your streak; missing a day restarts it
  at 1. Your best streak and total visits are remembered. Checking in twice
  on the same day is a friendly no-op that reports your standing.
- **Regulars Board** — the top 10 patrons, ranked by current streak, then by
  total visits, then by address, re-ranked on every check-in. The order is
  fully deterministic.
- **The board page** — `Render` draws the tavern board as markdown: running
  totals, the Regulars Board table, and the latest guestbook signatures with
  their dates. That page is what you see at the link above.

There is no admin and no backdoor: every interaction is a plain call from
your own address, and the realm's rules are the same for everyone.

## How it works

State is deliberately lean, because on-chain storage is metered per byte:

- the guestbook is a bounded ring — older signatures roll off the page but
  stay counted in the lifetime total;
- each patron costs one small record (last check-in day, current streak,
  best streak, total check-ins);
- the Regulars Board is a bounded slice of at most 10 addresses.

The "current day" comes from the block timestamp via the standard `time`
package (`time.Now().Unix() / 86400`), so streaks follow chain time, not
anyone's server. The caller of `Sign` / `CheckIn` is the previous realm in
the call chain (`cur.Previous().Address()`), the idiomatic Gno way — no
tx.origin tricks.

Guestbook messages are user-supplied text rendered into a public page, so
they are validated at write time (non-empty, single line, ≤ 140 runes) and
escaped for inline markdown at render time with `chain/markdown`.

## Interact with it

Open the realm page and read the board:
https://onyx.testnets.gno.land/r/g192pyukgxhknqqw4etyvl20300vhrlnpdywl0a2/tavern

Or from the command line with `gnokey` (Onyx testnet, chain id `onyx-1`):

```sh
ADDR=g192pyukgxhknqqw4etyvl20300vhrlnpdywl0a2
REALM=gno.land/r/$ADDR/tavern
RPC=https://rpc.onyx.testnets.gno.land:443

# Read the board
gnokey query vm/qrender -remote $RPC -data "$REALM:"

# Sign the guestbook
gnokey maketx call -pkgpath $REALM -func Sign \
  -args "Great stew, friendly gnomes. Five stars." \
  -gas-fee 12000ugnot -gas-wanted 10000000 \
  -chainid onyx-1 -remote $RPC <your-key>

# Check in for today
gnokey maketx call -pkgpath $REALM -func CheckIn \
  -gas-fee 12000ugnot -gas-wanted 10000000 \
  -chainid onyx-1 -remote $RPC <your-key>

# Look up a patron (streak, best streak, visits, known?)
gnokey query vm/qeval -remote $RPC \
  -data "$REALM.PatronStats(\"$ADDR\")"
```

You will need a gno.land account with some testnet GNOT for gas; the Onyx
faucet can help you get started.

## Run the tests

The realm ships with a unit test suite covering the guestbook ring bound,
the message guards, streak increments / same-day repeats / missed-day
resets, the Regulars Board ordering and cap, and the rendered page
(sections present, messages escaped):

```sh
gno lint .
gno test -v .
```

(`gno test` needs `GNOROOT` pointing at a gno source checkout.)

Two Gno testing quirks the suite is shaped around, documented in the test
file: a panic raised inside a crossing function cannot be recovered from
test code (on-chain it simply reverts the transaction), so the message
rules live in a `validateMessage` helper that is unit-tested directly; and
crossing calls must receive the realm value as an explicit parameter —
capturing it in a closure breaks caller identity.

## Tech notes

- Built with the official Gno toolchain **v1.8.0** for the Onyx / Test17
  testnet (chain id `onyx-1`).
- The realm imports **only the Gno standard library** (`time`, `strings`,
  `strconv`, `unicode/utf8`, and `chain/markdown` for render escaping) — no
  third-party packages.
- Deployed 2026-11-28, deploy transaction
  `854ba787e2c7ac5b9fd66020e30f8aad323116c35bc48aad6f324d6990673ebd`
  (block 1464354); the package passed the Gno Package Acceptance Service
  (GPAS) the same day.
- Gas notes from the live deployment: deploying the package used ~24.1M
  gas; a guestbook `Sign` call uses ~3.5M gas. The chain's block gas price
  is 1 ugnot per 1,000 gas, so size `-gas-fee` to at least
  `-gas-wanted / 1000`.

## Files

- `tavern.gno` — state, `Sign`, `CheckIn`, the Regulars Board logic, getters
- `render.gno` — the `Render(path)` board page
- `tavern_test.gno` — the test suite
- `gnomod.toml` — module definition

Built for the Gnome Tavern Hackathon on DoraHacks.
