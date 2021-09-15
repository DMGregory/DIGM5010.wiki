Discussing automata in-class and the duality between code/behaviour and data led me to thinking about ways that a pointer-drawn stroke on a canvas could encode and express behaviour. Could I "flatten the ontology" to squiggled curves, which themselves express how to make other squiggled curves, which and in turn be read as expressing...

I looked for simple patterns I could reliably recognize in a drawn stroke, regardless of the scale and orientation of the drawing. I wanted to avoid symbols that could easily be mistaken for a different symbol if drawn imprecisely with a mouse. Cusps made a natural starting point:

![Cursor drawing a downward-pointing V shape from left to right](https://github.com/DMGregory/DIGM5010/blob/main/Week0/Left.gif?raw=true)
![Cursor drawing an upward-pointing ^ shape from left to right](https://github.com/DMGregory/DIGM5010/blob/main/Week0/Right.gif?raw=true)
![Cursor drawing a counter-clockwise loop rising from a line drawn from left to right](https://github.com/DMGregory/DIGM5010/blob/main/Week0/LeftLoop.gif?raw=true)
![Cursor drawing a clockwise loop descending from a line drawn from left to right](https://github.com/DMGregory/DIGM5010/blob/main/Week0/RightLoop.gif?raw=true)

Each of these could map to a character or instruction to be read in the sequence the line was drawn. Loops can of course contain other shapes drawn inside them:

![Cursor drawing a a sequence of loops containing outward or inward-pointing cusps or a nested loop](https://github.com/DMGregory/DIGM5010/blob/main/Week0/LoopShapes.gif?raw=true)

Thinking of the first / "inward" crossing of a loop like an opening parenthesis, and the second / "outward" crossing like a closing parenthesis, any random continuous curve with arbitrary crossings will always map to a well-formed program with correctly-paired parentheses. (Though with the slightly unorthodox rule that dissimilar brackets - `[]` vs `()` - are allowed to interleave like `[(])`). This had an appealing match to the notion of random programs without syntax errors discussed in our first lecture.

What's more, programs composed of these shapes look similar to cursive writing - so writing random words or letters in cursive script becomes an intuitive way for a human user to explore the space of possible programs.

I decided to map these parentheses to conditional jumps / loops, similar to the way they're used in Brainfuck. Because an empty loop would either be a no-op or an infinite loop (either the conditions are wrong to enter the loop so it is skipped, or the conditions are right to enter the loop, and do not change inside the loop body, so it loops forever), I run a pre-process to convert empty loops into their own distinct instruction. That leaves us with the following instruction set:

- `^` Right corner: bend the curve being drawn clockwise
- `v` Left corner: bend the curve being drawn counter-clockwise
- `↬` Empty counter-clockwise loop: advance one unit along the curve being drawn
- `↫` Empty clockwise loop: rewind one unit along the curve being drawn
- `(` Counter-clockwise loop start: jump ahead to the matching `)` if the current segment of curve being drawn has zero (straight) or negative (counter-clockwise) curvature
- `)` Counter-clockwise loop end: jump back to the matching `)` if the current segment of curve being drawn has positive (clockwise) curvature
- `[` Clockwise loop start: jump ahead to the matching `]` if the current segment of curve being drawn has zero (straight) or positive (clockwise) curvature
- `]` Clockwise loop end: jump back to the matching `[` if the current segment of curve being drawn has negative (counter-clockwise) curvature

The curve being drawn then serves as both the output, and the working memory. Sites along the curve alternate between bendable sites, where `^` or `v` will introduce a circular arc into the curve, and foldable sites, where `^` or `v` will introduce a sharp corner (creating a `^` or `v` instruction in the output). Loops can be formed emergently, by chaining together multiple bendable segments with the same curvature sign.

Bends/folds can be stacked on a single site to make it bend/fold more sharply, or to erase a bend/fold.

[Try version 1.0 here](https://codepen.io/DMGregory/pen/jOwLopG) - input on the left (white) pane, watch the output on the right (black) pane. The console will also display each instruction as it's executed.