This week when browsing [Explorable Explanations](https://explorabl.es/), I was drawn to Dr. Michael Cook's articles on [Generative & Possibility Space](https://www.possibilityspace.org/tutorial-generative-possibility-space/) and [Sampling and Measuring Generators](https://www.possibilityspace.org/tutorial-sampling/index.html). I knew of Dr. Cook via his work with [ProcJam](https://www.procjam.com/) and [Danesh](http://www.danesh.procjam.com/) and included some of his work in my [Literature Review](https://github.com/DMGregory/DIGM5010/wiki/Literature-Review-1), so mimicking these explorables seemed like a good exercise to lay some foundation for my own research to build on.

The first article illustrates differences between **possibility space** (the set of possible content that fits some definition) and **generative space** (the set of content that could be produced by a particular generator) through examples of platformer game level generation algorithms.

I aimed to reproduce the three generators described in the first article:
- **Pure Random**: every tile is independently assigned either empty/solid/powerup. This generator's generative space encompasses the whole of the possibiltiy space, but the overwhelming majority are unplayable.

- **Shape-Based**: the generator draws a number of contiguous rectangles of all solid / all powerup blocks. The number of shapes is a tuning parameter that changes the level characteristics.

- **Level Chunks**: a level designer supplies a collection of level section prefabs, and the generator randomly attaches these end-to-end. This has the smallest generative space (only 8 to the power of chunk count outcomes) but the most consistent playability and the most easily-recognizable landmarks, highlighting the tension between fulfilling designer/player expectations vs offering surprises.

![Images demonstrating the 3 generators](https://github.com/DMGregory/DIGM5010/blob/main/Week4/CooksGenerators.jpg)

I started by **figuring out how to draw the tiles** into my canvas. I happened to recognize the particular tileset used in the articles as a [public domain asset created by Kenney](https://kenney.nl/assets/platformer-art-deluxe), which included SVG format vector versions. I added XML of these assets to the HTML section of my CodePen as `<svg>` elements. [A StackOverflow answer](https://stackoverflow.com/a/57502284/3064164) showed me how to copy the SVG data from these elements into an `<img>` element that I could then stamp into a canvas with `ctx.drawImage()`.

Once I had this working, I **refactored this into a `TileLibrary` class** that I could instantiate and have it search out all `<svg>` elements in the document, load them into images, and invoke a callback once all the loading was finished, without polluting the global namespace with the variables/methods used along the way. I gave it a `getImgage(tile)` function that would take a `Symbol` value and return the matching image, similar to a tile type enumeration I might use in a game engine.

Next I built a `MapChunk` class, with the intention that this could support both the representation of my whole level map to be generated, and also the individual chunks for the third generator type. Since these chunks are vertical slices of level arranged side-by-side, I stored the map data as an array of columns, themselves being arrays of tile `Symbol`s. 

I gave this class a `fill(tile, xMin, xMax, yMin, yMax)` method, which will fill a rectangular region of the chunk with the specified tile `Symbol`. For convenience, I made it so that omitting the last two arguments stamps just a single tile at `(xMin, yMin)`, and that the `tile` parameter could also be a function that returns the `Symbol` to place as a function of its x & y coordinates. This let me implement the random generator as a single `fill` invocation with a random tile selected at each location:

    map.fill(() => {
      let roll = Math.random();
      if (roll < p) return Tile.EXCLAMATION_BOX;
      if (roll < p+s) return Tile.SOLID;
      return Tile.NONE;
    }, 0, 0, columns, rows);

I also made the `fill` method return `this` map chunk, so that I could chain multiple calls to customize a map chunk in one line. This made it easy to author the list of level chunk prefabs used by the third generator:

    chunks: [
      new MapChunk(5, 10).fill(Tile.SOLID, 0, 8, 4, 9),
      new MapChunk(5, 10).fill(Tile.SOLID, 0, 8, 4, 9),
      new MapChunk(5, 10).fill(Tile.SOLID, 0, 8, 4, 9).fill(Tile.EXCLAMATION_BOX, 1, 5, 3, 5).fill(Tile.EXCLAMATION_BOX, 2, 2),
      // ...
    ]

**The `MapChunk` class also has a `draw` method** that takes a canvas rendering context and a tile library (and optional rectangle to draw within), works out the best-fit scale to fit itself in the drawing area, and then iterates over its tiles, stamping each one into the canvas.

I found that when draw at reduced scale with the default settings, the tiles would show **faint translucent gaps** along the lines where two colours met. The SVG had been set up so that wherever two colours met, their shapes would be cut exactly along the border between them, rather than one overlapping the other. That meant that the default anti-aliasing provided by the SVG attribute `shape-rendering="auto"` would make both coloured shapes slightly transparent in that edge, making a crack that the background colour could leak through. Changing this to `shape-rendering="crispEdges"` seemed to fix the problem. I also noticed similar gaps when placing the tiles side-by-side, so for a quick solution I spaced them by only 98% of their width, allowing 1% overlap with the neighbour on each side, which closed the gaps unless the tiles were drawn very small.

**The last step was to write my generators**. I made a `Generator` class whose constructor accepts a generation method and a parameters object, so I could quickly stamp out new generator variants and change between them as data objects. With the generation parameters contained in one specific object, I could later traverse that object to display appropriate UI toggles to modify those parameters. This made setting up a new generator very concise:

    new Generator("Shape-Based",    // Name (to keep track of which is which)    
      (map, params) => {            // Generation method (the workhorse)
        const {columns, rows} = map.getDimensions();
      
        for(let i = 0; i < params["Shape Count"]; i++) {
          let x = Math.floor(Math.random() * columns);
          let y = Math.floor(Math.random() * rows);
          let width = Math.floor(Math.random() * 5);
          let height = Math.floor(Math.random() * 5);
          let tile = Math.random() < 0.5 ? Tile.SOLID : Tile.EXCLAMATION_BOX;
          map.fill(tile, x, y, x+width, y+height);
        }  
      },
      { "Shape Count": 20}          // Parameters object
    )

With that, I was able to add a `<select>` element that would choose between my array of different generators, and respond to its `onchange` event to re-generate the map, as well as to update the displayed UI elements to control the selected generator's parameters.

[Try it here](https://codepen.io/DMGregory/pen/LYLKaRR).
