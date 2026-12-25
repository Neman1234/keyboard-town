# The town inside your keyboard

A tiny interactive world where every key is a house and somebody lives in it.

## Play

**[Play it here](https://neman1234.github.io/keyboard-town/)**, or open `index.html` in a browser. There is nothing to install or build.

- **Press or tap a letter** to call its resident out to the square.
- **Type a word, then press Enter** (or just pause) and they act it out.
  Try `rain`, `night`, `flood`, `pizza`, `boo`, `cat`, `party` or `flip`.
- **Type a word they don't know** and they improvise.
- **Tap things**: the sun, the dog on the space bar, the empty plot.
- **Backspace** sends the last resident home. **Start over** resets the town.

There is a surprise. To find it, stop typing.

<details>
<summary>Spoiler</summary>

Leave the keyboard alone for a few seconds and the town types to you. It asks
your name, and if you answer, a house with your name on it lands on the plot
marked "Reserved". It is still there when you come back in the same browser.

</details>

## How it works

One HTML file with no libraries. The town and all 26 residents are drawn in code
on a canvas, and the notes are generated with the Web Audio API. The only thing
loaded from the web is the Fredoka font. Your name and the residents you have met
are saved in your browser and are not sent anywhere.

It works with a keyboard or by touch, and calms its motion if your system asks
for reduced motion.
