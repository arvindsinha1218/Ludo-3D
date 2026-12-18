# Ludo 3D

**[Play now in your browser](https://arvindsinha1218.github.io/Ludo-3D/)**

![The game in play: elephants, parrots, tigers and peacocks on a four-colour Ludo board in a palace lotus pool](screenshot.png)

A 3D animated Ludo game that runs in the browser. Roll a tumbling die, hop your animals around a board in a palace courtyard, send rivals back to their yards, and be the first to bring everyone home.

Two to four players, each a person or the computer, sharing one screen.

## How to play

**The goal:** get all your pieces from your yard, around the board and into the middle before anyone else.

| Colour | Animal |
| --- | --- |
| Red | Elephant |
| Green | Parrot |
| Yellow | Tiger |
| Blue | Peacock |

### Your turn

1. **Roll the die.** You need a six to bring a piece out of your yard onto your start square, the coloured one with the arrow.
2. **Pick a piece.** Every piece you can move gets a number, and a ring shows where it would land. A red ring means a capture. If there is only one possible move, the game makes it for you.
3. **Go round clockwise.** After nearly a full lap, your piece turns into the lane of your own colour, where no rival can follow.
4. **Reach the middle.** You need the exact number. If the roll is too high, that piece can't move.

If none of your pieces can move, your turn passes.

### Captures and safe squares

- Land on a rival's piece to send it back to its yard. It needs another six to come out again.
- Pieces on the four starred squares and the four coloured start squares can't be captured. Nor can pieces in their home lane.

### Extra rolls

You roll again when you:

- roll a six
- capture a rival
- get a piece to the middle

Three sixes in a row end your turn, and the third six doesn't move anything.

### Winning

The first player to get every piece to the middle wins. If at least two others are still racing, choose **Play on** to settle the remaining places.

### Tips

- Stop on a star when a rival is one to six squares behind you.
- Bring pieces out early, so that you have a choice on every roll.
- The further a piece has travelled, the more you lose if it is captured.

## Controls

| Action | Mouse or touch | Keyboard |
| --- | --- | --- |
| Roll the die | Click the die or **Roll the die** | Space or Enter |
| Move a piece | Click the piece, its ring or its move button | 1 to 4 |
| Turn the board | Drag | |
| Zoom | Scroll or pinch | |
| Full screen | The full-screen button | F |

The buttons at the top right reset the view, turn sound on or off, switch full screen on and off, and open the players and rules. The full-screen button only appears where the browser allows it, so you won't see it on an iPhone.

## Options

Open **Players and rules** to name the players and choose who is a person, the computer or not playing. You can also turn on:

- **Short game:** two pieces each instead of four.
- **Two pieces together block rivals:** rivals can't land on or pass two of your pieces sharing a square.
- **Faster moves:** speeds up the animation.

Player and rule changes apply when you start a new game. Faster moves applies straight away.

The game saves itself in your browser, so you can close the page and carry on later.

## Run it yourself

Download or clone the repo and open `index.html` in a modern browser. There is nothing to install or build.

```
git clone https://github.com/arvindsinha1218/Ludo-3D.git
```

You need an internet connection, because the 3D library and fonts load from the web, and a browser with WebGL (3D graphics) turned on.

## How it's made

Everything is in `index.html`: plain HTML, CSS and JavaScript, with [three.js](https://threejs.org/) for the 3D graphics. The animals, board and palace are built in code, and the sounds are generated in the browser, so there are no model or audio files. The rules sit in their own script block, separate from the drawing code.

## License

Released under the [MIT License](LICENSE).
