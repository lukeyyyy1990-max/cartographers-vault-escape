# The Cartographer's Vault

A single-room, single-screen point-and-click escape room built for make.fun.
Fully offline: one HTML file, inline CSS and JS, WebAudio synthesized sounds,
no external assets, no libraries, no network requests.

## How to play

Open `game/index.html` in any desktop browser. Click hotspots around the room
to examine them; hover shows a label. Collected items appear in the inventory
bar at the top. Use the hint button (or press `H`) when stuck. Panels close
with `Esc`; keypads accept the number keys and `Enter`.

## Puzzle chain

1. Star chart on the wall shows three tide bells marked **4, 1, 7**. Set the
   desk drawer dials to **4-1-7** to open it: brass lens plus a note giving
   the book order **Ember, Tide, Frost, Bloom**.
2. Pull the four books on the shelf in that order to open a hidden compartment
   with a **crank handle**.
3. Attach the crank to the window winch and turn it: the moonlight beam moves
   onto a harbour clock stopped at **11:35**.
4. Open the safe with code **1135**: a **ceramic fuse**.
5. Put the fuse in the desk lamp; it lights up. Use the lens on the star chart
   under lamplight to read tiny text: **charted 1874**.
6. Enter **1874** on the door keypad. Dawn breaks: escaped, with elapsed time
   and hints used shown on the ending screen.

## Screenshot modes

Append a query string to the page URL:

- `?shot=start` — initial room (cover shot)
- `?shot=play` — mid-game state: drawer open, lens and note in inventory, book
  panel open
- `?shot=end` — escaped ending screen

## Badges

[![make.fun · best-escape-room-game-20261221-1600](https://make.fun/badge/best-escape-room-game-20261221-1600.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600) [![rank](https://make.fun/badge/best-escape-room-game-20261221-1600/lukeyyyy1990-max/cartographers-vault-escape/rank.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600) [![reward](https://make.fun/badge/best-escape-room-game-20261221-1600/lukeyyyy1990-max/cartographers-vault-escape/reward.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
