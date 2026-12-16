# Night Cathedral

The cathedral is dark. A bell rings somewhere ahead. Each room gives you a sound, a sign and a choice about which way to go.

![The side chapel has one lit window. The bell's visual cue points to the altar.](images/chapel.png)

## Play in a browser

Download [index.html](index.html) with GitHub’s **Download raw file** button. Open the saved file in a browser. The entire game is in that one file.

- Choose sound or play by eye. Press **Tap** or **Space** to listen for the next clue.
- Try a doorway. If you missed the clue, **Ring again** repeats it for free.
- You can take back one move. A wrong turn might send you back a room.

I wanted the labyrinth to be playable with the speakers off. Each room pairs the audio clue with a symbol, a color and a line of text. The sounds come from the browser’s Web Audio API. Speech depends on the voices available on your device.

## A small design experiment

In the [source](index.html), compare the room descriptions, the table of exits and the signs drawn in SVG. Change a connection, then play once by ear and once by eye. Can you find the same route both ways?

The original game source is under [MIT](LICENSE). The screenshot is outside the source license.
