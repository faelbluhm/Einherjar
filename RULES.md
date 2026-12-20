# Einherjar: rules

By Rafael de Carvalho Bluhm

## The idea of the game

Einherjar is a strategy game for 2 players in which nothing is lost: a captured Soldier changes sides, and the Valkyrie descends from the sky when the first warrior falls.

The game revolves around the **hand**: the pieces that wait off the board to enter. The rest (9x9 board, kings locked in castles, pieces from chess and xiangqi) is the base that supports this idea.

**Design principle: nothing appears out of nowhere.** Every piece in the hand enters next to one of your own pieces and never inside a castle. The Valkyrie, the strongest piece, enters only once, and only after the first loss that is not a Soldier. The Soldiers, the weakest pieces, return to the game as many times as they are captured.

## Board and starting position

The board has 9x9 squares, no river, with files a to i and ranks 1 to 9. White moves first.

```
    a  b  c  d  e  f  g  h  i
 9  r  n  m  g  k  g  m  n  r
 8  .  .  h  .  .  .  h  .  .
 7  s  s  s  s  s  s  s  s  s
 6  .  .  .  .  .  .  .  .  .
 5  .  .  .  .  .  .  .  .  .
 4  .  .  .  .  .  .  .  .  .
 3  S  S  S  S  S  S  S  S  S
 2  .  .  H  .  .  .  H  .  .
 1  R  N  M  G  K  G  M  N  R

 Uppercase = white   lowercase = black
 R Rook  N Knight  M Mage  G Guard  K King
 H Harpy  S Soldier  V Valkyrie
 In each player's hand: 1 Valkyrie
```

- **Castles:** each King is locked in a 3x3 castle. White’s runs from d1 to f3; black’s, from d7 to f9.
- **Enemy territory:** for white, ranks 7, 8 and 9; for black, ranks 1, 2 and 3. It changes how the Soldiers move.
- **White:** on rank 1, from a1 to i1, Rook, Knight, Mage, Guard, King, Guard, Mage, Knight, Rook. Harpies on c2 and g2. Nine Soldiers on rank 3. The Valkyrie starts in the hand.
- **Black:** the mirror of white, with the King on e9, Harpies on c8 and g8, Soldiers on rank 7 and the Valkyrie in the hand.
- **Mages:** the four Mages (c1, g1, c9 and g9) start on dark squares, but they can change color by moving 1 square straight in their own territory (see “The pieces and how they move”).

## The pieces and how they move

Almost every piece has the name its movement already has in chess or xiangqi. The Mage and the Valkyrie have names from the game’s theme; the list below says how each one moves.

All pieces capture by taking the square of the enemy piece, except the Harpy, which has its own rule. No move may leave your own King in check.

- **King:** moves 1 square in any direction, like the chess king, but without leaving the castle, like the xiangqi general.
- **Guard:** moves 1 square in a straight line (forward, back, left or right) and can leave the castle. Chess has no such piece; in chess variants this move is called the vizier.
- **Rook:** moves any number of squares in a straight line, without jumping over pieces. Same as in chess.
- **Mage:** moves any number of squares diagonally, without jumping over pieces, like the chess bishop. In its own territory (your first 3 ranks), it also moves or captures 1 square in a straight line, and so can change color. It comes from the xiangqi elephant.
- **Knight:** moves in an “L” and jumps over any piece in its way. Same as in chess.
- **Harpy:** when not capturing, moves like the Rook. To capture, it jumps exactly one piece (of any color) in the same rank or file and lands on the first piece after it, if that piece is an enemy. There may be empty squares before and after the jumped piece. It does not capture without jumping, nor by jumping two pieces. It moves like the xiangqi cannon.
- **Valkyrie:** moves like the Rook and the Mage together, like the chess queen. She starts in the hand and descends from the sky to the board; see the section “The hand”.
- **Soldier:** is the xiangqi soldier, with one difference: in enemy territory, it can also move backward.
  - Outside enemy territory, it moves 1 square forward.
  - In enemy territory, it moves 1 square in a straight line in any direction: forward, back, left or right.
  - It captures the same way it moves. It never captures diagonally.
  - If it leaves enemy territory by moving backward, it goes back to moving only forward.
  - It is not promoted. On the last rank, it keeps moving sideways and backward.

## The hand: Valkyrie and captured Soldiers

The hand is each player’s set of pieces that are off the board. It is visible to both players.

Placing a piece from the hand on an empty square uses your whole move. It counts as a move for all purposes: it can block a check and avoid defeat for having no move. The placed piece cannot leave either King in check, not even when it becomes the piece a Harpy needed to jump.

**Where it enters:** every piece in the hand enters an empty square next to (the 8 surrounding squares, diagonals included) any piece of yours, the King included. It never enters inside a castle, neither your own nor your opponent’s.

In the story, the captured Soldier becomes a prisoner and, when he returns, reports to one of your troops. The Valkyrie descends from the sky when the first warrior falls, to join her own side. The castles are walled: nobody appears inside, you only get in by walking.

**Valkyrie**

- Each player starts with 1 Valkyrie in hand.
- She enters only once, and only after you lose a piece that is not a Soldier (Rook, Knight, Mage, Guard or Harpy). She enters like every piece from the hand: next to a piece of yours and outside the castles.
- She cannot enter giving check, like every placed piece.
- If captured, she leaves the game and goes to nobody’s hand.

**Captured Soldiers**

- When you capture a Soldier, it goes to your hand and becomes yours.
- You can place him on an empty square next to a piece of yours, including in enemy territory, but never inside a castle.
- He moves forward from his new owner’s point of view, according to the square where he entered: if he enters enemy territory, he already moves sideways and backward.
- The other captured pieces (Rook, Knight, Mage, Guard, Harpy and Valkyrie) leave the game.

## How to win and when it is a draw

You lose the game in two cases:

1. **No legal move:** on your turn, you have no move that leaves your King out of check. This covers checkmate and also stalemate (having no move without being in check). Placing a piece from the hand counts as a move.
2. **Only the King:** after your opponent’s move, you have only the King on the board and nothing in hand (neither Valkyrie nor Soldiers).

The King is never captured: the game ends before, when the player in check has no legal move.

The only way to draw is by repetition: the same position appears 3 times, with the same player to move and the same pieces in both hands. But if only one player gave check on every one of their moves since the position first appeared, that player loses (perpetual check).

## The name

In Norse myth, the einherjar are warriors who fell in battle and were taken to Valhalla by the Valkyries, to fight again. Like them, captured Soldiers come back to the fight, and the Valkyrie descends when the first warrior falls.
