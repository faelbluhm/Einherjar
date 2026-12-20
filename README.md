# Einherjar

Created by Rafael de Carvalho Bluhm.

Einherjar is a strategy board game for 2 players. It mixes chess, xiangqi and shogi on a 9x9 board where each King is locked inside a castle.

Nothing is ever fully lost: a captured Soldier changes sides and comes back to the board, and the Valkyrie descends from the sky when your first warrior falls. The goal is to besiege the enemy King inside his castle until he has no legal move.

In Norse myth, the einherjar are warriors who fell in battle and were taken to Valhalla by the Valkyries, to fight again. In this game, too, the fallen come back.

## Play

Open `index.html` in any web browser to play against the AI. It needs no installation and no server. New players can tap **Tutorial** for 10 short lessons played on the board.

If GitHub Pages is turned on for this repository, the game can also be played online at https://faelbluhm.github.io/einherjar/.

## Rules in short

- **Board:** 9x9 squares. White moves first.
- **Castles:** each King stays inside a 3x3 castle (d1–f3 for white, d7–f9 for black).
- **Pieces:** King, Guard, Rook, Knight, Mage, Harpy and Soldier start on the board. The Valkyrie starts in the hand.
- **The hand:** a captured Soldier joins your hand. On your turn you can place a piece from your hand on an empty square next to one of your pieces, never inside a castle, and never giving check.
- **Valkyrie:** moves like a chess queen. She enters only once, and only after you lose a piece that is not a Soldier.
- **Winning:** your opponent has no legal move (checkmate or stalemate), or has only the King left with an empty hand.
- **Draw:** the same position three times. Whoever gives perpetual check loses instead.

The full rules are in [RULES.md](RULES.md).

| Piece | Moves like |
| --- | --- |
| King | Chess king, but never leaves the castle |
| Guard | 1 square straight (forward, back or sideways) |
| Rook | Chess rook |
| Knight | Chess knight (jumps) |
| Mage | Chess bishop; in its own territory it can also step 1 square straight |
| Harpy | Xiangqi cannon: moves like a rook, captures by jumping exactly one piece |
| Soldier | 1 square forward; in enemy territory, 1 square straight in any direction |
| Valkyrie | Chess queen, enters from the hand |

## Repository

| Path | What it is |
| --- | --- |
| `index.html` | The game: play against the AI in the browser |
| `RULES.md` | Full rules |
| `LICENSE` | MIT License |

## License

The code and texts are released under the [MIT License](LICENSE). You can use, change, share and sell them, as long as you keep the copyright notice.
