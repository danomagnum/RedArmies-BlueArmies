# Blue vs Red

A simple turn-based toy army game for little kids. Blue plastic army men fight red ones in a backyard. Play against the computer or a friend, with a game controller, the keyboard, a mouse or a touch screen.

## Getting started

Open `index.html` in a web browser. There is nothing to install.

The game opens with the **Meet the army!** parade, which shows every piece. Press any button to go to the title screen. There:

- **1 player / 2 players:** in 1-player mode the computer plays Red. Its pieces move 1 square less, to make it easier.
- **Meet the army:** plays the parade again, with the computer saying each piece's name.
- **Options:**
  - **Map size:** small, medium or large.
  - **Castle damage:** full or half. Half is the default.

If nobody touches the title screen for 45 seconds, the parade starts playing again by itself.

## How to win

Knock over the other side's **castle**, or knock over all of its pieces that can move. Guard towers don't count: a side with only towers left has lost.

## Taking a turn

Blue goes first. On each turn you do **one** thing:

1. **Move one piece.** Pick it, then pick a yellow square. After moving, it shoots at the **closest** enemy automatically.
2. **Fire a guard tower.** Pick the tower, then pick it again. It shoots at the closest enemy.
3. **Buy something from the shop.** Buying uses up your turn.
4. **Skip your turn.**

### Hitting

Every shot has a chance to miss, and the farther away the target is, the more likely a miss. Before you move, the game shows the chance as a percentage over the target.

| Shooter | Chance to hit |
|---|---|
| Most pieces | 100% right next to the target, 25% less for each extra square, never below 25% |
| Tank and guard tower | Lose 25% every **2** squares instead of every square |
| Rocket truck | 100%, then 50%, then 25% |
| Howitzer | Backwards! 25% right next to the target, 25% better for each square away, 100% from 4 squares or more |

### Money and coins

- **Allowance:** each side gets **$1** at the start of each of its turns.
- **Coins:** each turn there's a 1 in 4 chance a gold coin appears somewhere far away from everyone. Stop a piece **on** the coin to grab $1. Passing over it doesn't count.

### The map

- **Water** blocks everything except the helicopter.
- **Trees and rocks:** to climb one, you must be standing right next to it. Climbing onto it takes your whole move, and you move normally off it next turn. Going straight from one tree or rock to another works the same way.
- **Vehicles** (tank, rocket truck, howitzer) can climb rocks but not trees.

## The shop

Open the shop by pressing **Shop** (Y/X on a controller, Q on the keyboard), by moving down off the bottom of the map, or by picking your castle. Items you can afford are bright, and the rest are greyed out.

- **New pieces** appear on an empty grass square within 2 squares of your castle.
- **Guard towers** go anywhere on your half of the map, up to 3.
- **Air strikes** can target any square.
- **Hearts** go on one of your hurt pieces.

## The army

| Piece | Price | Hearts | Attack | Move | Special |
|---|---|---|---|---|---|
| Soldier | $3 | 2 | 1 | 3 | Climbs trees and rocks |
| Bazooka | $4 | 2 | 1–3 | 3 | Strong against tanks |
| Tank | $6 | 4 | 2 | 4 | Hits hard, aims far |
| Howitzer | $3 | 2 | 1 | 2 | Best from far away |
| Rocket truck | $4 | 3 | 1 | 6 | Super fast, strong against air |
| Helicopter | $4 | 2 | 1 | 6 | Moves over anything |
| Guard tower | $4 | 3 | 1 | can't move | Shoots far |
| Castle | — | 6 | — | — | Protect it! |

**What each piece does**

- **Soldier:** the basic army man.
- **Bazooka:** does 3 damage to tanks, howitzers and rocket trucks, 2 to guard towers and castles, and 1 to everything else.
- **Tank:** the toughest piece, and it aims well from far away.
- **Howitzer:** a cannon that's bad up close and great from far away.
- **Rocket truck:** the fastest piece, but its aim falls off quickly. It does **double damage (2) to helicopters**.
- **Helicopter:** flies over water, trees and rocks without slowing down, and can stop on them. It can fly over its own side's pieces but can't stop on them. Enemy pieces block it.
- **Guard tower:** stays put and shoots when you pick it twice. It has a tank's aim and a soldier's damage.
- **Castle:** your home base. If it falls, you lose. With the **Half** castle damage option (the default), every hit on a castle does half damage.

**Shop extras**

| Item | Price | What it does |
|---|---|---|
| Heart | $5 | Gives one of your hurt pieces 1 heart back, up to its normal amount. Castles too. |
| Air strike | $6 | A plane bombs any square: 2 damage there and 1 to the 4 squares next to it. It hurts **everyone**, your own pieces too. |

### Starting armies

Each side starts with a castle, 3 soldiers, a bazooka, 2 tanks, a rocket truck and a howitzer. In 1-player mode Red starts with one tank fewer.

## Damage table

How many hearts a hit takes off, for each shooter and target:

| Attacker ↓ / Target → | Soldier | Bazooka | Tank | Howitzer | Rocket truck | Helicopter | Tower | Castle (Full / Half) |
|---|---|---|---|---|---|---|---|---|
| Soldier | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 / ½ |
| Bazooka | 1 | 1 | 3 | 3 | 3 | 1 | 2 | 2 / 1 |
| Tank | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 / 1 |
| Howitzer | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 / ½ |
| Rocket truck | 1 | 1 | 1 | 1 | 1 | 2 | 1 | 1 / ½ |
| Helicopter | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 / ½ |
| Guard tower | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 / ½ |
| Air strike, aimed square | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 / 1 |
| Air strike, next to it | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 / ½ |

## Controls

| Action | Controller | Keyboard | Touch / mouse |
|---|---|---|---|
| Move the cursor | D-pad or left stick | Arrow keys or WASD | — |
| Pick / go | A | Space, Enter or Z | Tap a piece or square |
| Back / cancel | B | X, Esc or Backspace | **Cancel** button |
| Open the shop | X or Y | Q | Tap a shop item |
| Skip turn | Start | E or Tab | **Skip turn** button |
| Restart (asks first) | Select | R | **Restart** button |
| Fullscreen on / off | — | F | **Fullscreen** button (top right) |

Two controllers can be plugged in at once for 2-player games.
