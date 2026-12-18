# Four Banners — A Duel of Suits

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/CleitonMarques-oss/four-banners/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/CleitonMarques-oss/four-banners/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

An original two-player card game for the browser: you against an AI opponent
(the Squire, the Knight, or the Bannerlord), fought across four banner lanes —
the Spire ♠, the Ember ♥, the Vault ♦, and the Grove ♣.

## How to run

Open `game/index.html` in any modern desktop browser. That is all: the game is a
single self-contained file with no server, no network access, no external
assets, fonts, or libraries. It works from `file://` and fully offline.

## Rules

- A standard 52-card deck is shuffled each round; both sides are dealt
  **6 cards**.
- Each turn, both sides commit one card to a lane **face down**, then reveal
  together — neither side sees the other's card before choosing.
- A card scores its rank: 2–10 at face value, Jack 11, Queen 12, King 13,
  Ace 14.
- **Affinity:** a card played into its own suit's lane scores **+3**
  (marked with a gold `+3` badge on the card).
- Each lane holds at most **3 cards per side**.
- After 6 turns, the higher total in a lane raises that lane's **banner**.
  Winning a lane by **12 or more** raises a second banner (★★).
- Most banners wins the round; a banner tie is broken by total margin across
  all four lanes. A perfect tie is a drawn round.
- First to win **3 rounds** takes the match.

## Controls

- Click a card in your hand, then click a lane to commit it (click the card
  again to deselect).
- Keyboard: `1`–`6` select a card; `Q` / `W` / `A` / `S` commit it to the
  Spire / Ember / Vault / Grove lane. Lanes are also focusable and respond to
  `Enter` / `Space`.
- **Opponent** selector changes AI strength (applies immediately).
- **New match** reshuffles and resets the score at any time.

## The opponent

The AI evaluates every legal card/lane combination against the revealed board:
banner swings (including the 12-point double banner), lane margins, affinity
bonuses, and conserving high cards early in the round. It commits without
seeing your face-down card. The Squire plays loosely, the Knight picks among
its best few moves, and the Bannerlord always plays its best move — strong,
but beatable with affinity plays and well-timed sacrifices.

## Tech notes

- One file: semantic HTML, hand-written CSS (gradients, card faces, deal/flip
  animations, responsive layout, `prefers-reduced-motion` support), and
  vanilla JavaScript. No dependencies.
- Accessible touches: live-region status announcements, labelled controls,
  visible focus rings, and full keyboard play.
