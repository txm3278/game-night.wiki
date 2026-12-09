A two-player card game on a 5×5 board: beat your opponent's cards with higher ones, stay linked to your home row, and hold the most ground when the cards run out. Friends can watch.

**Play:** https://txm3278.github.io/game-night/outrank/

**On this page:** [How to play](#how-to-play) · [Seats and watching](#seats-and-watching) · [During a game](#during-a-game) · [The replay and move ratings](#the-replay-and-move-ratings) · [Options](#options)

## How to play

1. Red against Black. Each player gets half a deck: Red has the hearts and diamonds, Black the spades and clubs. Aces are high.
2. The board is 5×5, and your home row is the edge nearest you.
3. To start, both players secretly place a card in the middle of their home row. The lower card moves first. On a tie, each player places another card on either side of their first one.
4. On your turn, play one of your three cards on an empty space or on top of a lower card (yours or theirs), or discard one. Then draw back up to three straight away (the new card takes the place of the one you played), so you can plan your next move during the other player's turn. Covered cards stay in the pile, and anyone can click a pile to see them.
5. Every card must link back to your home row through spaces you hold: up, down, left or right, not diagonally.
6. When both players run out of cards, whoever holds the most spaces wins. A tie on spaces is a draw, unless the host turns on the tiebreak: then whoever has more spaces still linked to their home row wins, then whoever discarded fewer cards.
7. Either player can offer a draw, which the other accepts or turns down (playing on turns it down too), or resign, which gives the other player the win. Both count on the scoreboard and in a match. Against the practice bot, it takes a draw only when it holds fewer spaces than you.

## Seats and watching

- **Seats:** the first two people in the room play; anyone else watches.
- **Taking over:** someone watching can take over a seat if a player has been gone for 30 seconds (or left on purpose), and whoever takes over a seat on turn gets a full turn of their own. Between games, anyone can sit in for a player who's offline.
- **The host** can end a game that can't go on and swap colors between games, and a scoreboard keeps track of the night.
- **Rematch:** after a game either player can ask for a rematch: the next game starts once both have.

## During a game

- **The board:** each space is framed in the color of whoever holds it, and spaces cut off from home are hatched.
- **Catching up:** a list of the latest moves helps anyone watching or coming back catch up, and anyone can step back through the moves so far without leaving the game.
- **Confirm moves:** each player can turn it on, so a card is only played on a second tap of the same space, and Discard needs a second press too.
- **Nudge:** with no turn timer, anyone waiting can nudge a slow player after 30 seconds, at most once every 20 seconds: they hear a sound and see a message, and their tab's title flashes.
- **On a keyboard:** 1, 2 and 3 pick a card (during the other player's turn too, to plan ahead), the arrow keys move between the spaces it can go on, Enter plays it, D discards it and Escape lets go.

## The replay and move ratings

After a game, anyone can step through it move by move, from the opening cards to the last discard (the arrow keys work too), or press **Play** to watch it go by. The other player's discards stay face down, and so do their grades.

Each move is rated by how it compares with the best move open then, judged the way the Hard bot judges from what that player could see:

| Grade | Mark |
| --- | --- |
| Best | ★ |
| Excellent | ! |
| Good | ✓ |
| Inaccuracy | ?! |
| Mistake | ? |
| Blunder | ?? |

- Opening cards and moves the turn timer made aren't rated.
- Missing a free capture, or throwing away a high card for nothing, is a Blunder.
- On your own moves you're also shown what would have been better and why.
- Each player gets an accuracy score. The accuracy and the count of each grade take in every move, hidden discards too, but only the moves of the person named on the row: if the practice bot or someone else played that color first, those moves are left out, and the row says how many.

## Options

The host picks these in the waiting room, between games.

- **Rules:** the standard game; "Cut-off spaces don't score", where at the end only spaces still linked to your home row count; or "A 2 beats an ace", where a 2 can be played on an ace (and an ace still beats a 2).
- **A tie on spaces:** left as a draw (the default), or broken by the tiebreak: more spaces still linked to home wins, then fewer discards.
- **Turn timer:** off, 30, 60 or 90 seconds a turn, and the same to choose each opening card. A player who runs out of time discards their lowest card, and one who hasn't chosen an opening card has their middle card placed, so a stalled game keeps moving.

### Matches

Single games, best of 3 or best of 5. The first to win 2 (or 3) games takes the match, and the header shows each player's wins.

- Colors swap after every game (and on into the next match), and a drawn game doesn't count, so the match goes on until someone has won enough.
- If someone new sits down, a new match starts. Changing the match length part way through a match asks first, since it ends the match.
- Between games, the waiting room shows each player in the color they'll play next, and the host can end the match there even while one of its players is away.
- Someone who leaves and comes back under the same name keeps their place and wins, and the game they just finished shows as theirs. If they drop out mid-game, the place waits for them to come back and finish it, or goes to whoever of that name takes over their seat.

### The practice bot

The host can put a bot in an empty seat, at Easy, Medium or Hard, to learn the game or play alone.

- It plays only from what its own seat can see, like a person: never your hand or the order of either deck. Hard counts the cards it has seen on the board and looks one move ahead.
- Games that start against it don't count on the scoreboard, even if someone takes its seat part way through; anyone can take its seat, even mid-game.
- Playing against it, **Hint** shows what the bot would do in your seat, and why.
- The host can also put a bot in both seats, and everyone watches it play itself.

See [In both games](In-both-games) for symbols, reactions and moving the room to Crosstalk.
