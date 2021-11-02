In week 5, we looked at **Markov Chains** as ways of generating time series or sequential data with some coherence with what came before. In class, I experimented with assembling sentences [at a granularity of words](https://codepen.io/DMGregory/pen/OJjRjvK), or [n characters](https://codepen.io/DMGregory/pen/abymyej).

In parallel, I was working through my [literature review](https://github.com/DMGregory/DIGM5010/wiki/Literature-Review-2), and was finding a lot of work on generators that considered the **form** of a video game level as the primary artifact to learn / generate, and the **path** of the player through that artifact as a second-order consequence to attend to later. Some generators tried to build-in navigability constraints, or introduce post-processing steps to filter out or fix up unnavigable levels. Others looked at path information in a learning corpus or template as a hint, but still one to use to inform placement of visible geometry as the generator's primary action.

I wondered whether it would be feasible to **generate the player's path of movement and action through the level first**, and then consider **geometry placement as a second pass to serve that path**. Other generators I'd researched had found improvements in output quality by considering paths as an ingredient, so that gave me an inkling this could be fruitful.

And it dovetailed with our work on Markov Chains! So I decided to test this out by [adding a **new original generator** to my earlier platformer level generation CodePen](https://codepen.io/DMGregory/pen/dyzNBeo).

I designed a set of states and transitions that could represent standing/walking on a platform (`_`), and the launch (`j`), rise (`^`), hangtime (`.`), and falling (`v`, `V`, `|`) phases of a jump. The different symbols within a jump help to control the maximum jump height, and limit the horizontal travel so the arcs somewhat resemble parabolas (with wiggle room for platformer-style air steering). To ensure a jumping part of the path didn't cross through a tile that needed to be a floor for a standing portion, I also added an extra symbol to represent this reserved space (`#`).

With that, a path through a platformer might look something like this:

```
    .
   ^ v    .
  j   V  ^ __.
___   | j  ## v
###   ___      V
      ###       ___
                ###
```

Each state transition also included information about whether the next state needed to occur in the same row, the row above or below, and whether the next state could be in the column to the left/right, or only in the same column (used for the final, plummeting phase of the fall, where gravity overpowers air steering). I wanted to **allow both leftward and rightward movement**, to overcome biases in many generators I'd found in my research which could not generate backtracking, detours, switchbacks, or multiple parallel paths.

My Markov Chain starts with a `_` grounded state at a random place on the left side of the map, and loops until it enters a grounded state at the right side of the map (or until a maximum iteration count is exceeded). In each loop it builds a shortlist of which transitions are valid, taking into account some geometric limitations:

- When falling near the bottom of the map, only landing into a `_` grounded state is permissible (solution path can't fall down a pit!)
- When near the top of the map, jumping `j` states are forbidden, to keep from jumping off the top of the map.
- Aerial states are allowed to cross over other aerial states (otherwise the generator could get trapped behind a wall of its own previous jump).
- Grounded states may only be placed in empty sites where there's empty room below for a `#` floor reservation, or on top of previous grounded states (eg. jumping back to the same platform after a detour)

My generator runs this Markov process up to 30 times, retrying if the path got into a state impossible to resolve with my first naive state graph, or if it meandered too long without reaching the exit. Experimentally, usually 10 or fewer runs suffices, but this gives a margin for error when users modify the generator parameters. (I built in a rightward bias to favour/disfavour moving to the right, though I found I like the look of levels with zero bias, so I've made that the default)

Once it has a valid path, it sets to work converting it to level geometry. This includes:

- Creating a solid tile under every `_` grounded state. If there are no movement paths below this tile in its column, then the entire column is filled to create plateaus. Otherwise they're left as floating platforms.

- Placing an enemy on some `_` grounded state platforms (up to an `Enemy %` parameter), if there's room above them for a player to stomp them.

- Placing a "!" power-up box above some `_` grounded state platforms (up to a `Powerup %` parameter), if there's room above them to jump to it. This can stand in for the solid block for another grounded state above.

- Placing coins on some `^` or `v` states (up to a `Coin %` parameter), just shy of the apex of a jump.

I also modified the map's drawing routine to show the path, if available.

I'm very pleased with [the results](https://codepen.io/DMGregory/pen/dyzNBeo) so far:

![Animated slideshow of generated levels](https://github.com/DMGregory/DIGM5010/blob/main/Week5/platformer-slideshow.gif)

I expected more variability than the "chunk-based" generator, while keeping its guaranteed playability and plausible-looking semantics. **What I didn't expect was for *some* generated levels to show such personality**.

It may just be pareidolia, or my own bias for creating the generator (future work: apply some of the metrics for assessing generated platformer levels found in my [literature review](https://github.com/DMGregory/DIGM5010/wiki/Literature-Review-2)), but there some **patterns that arise that look surprisingly like a level designer expressing deliberate themes**...

Here we see a level where "the designer" has inserted a canyon playground with more non-linear traversal options and more challenging enemy encounters, as a break between conventional plateau-hopping:

![Canyon example](https://github.com/DMGregory/DIGM5010/blob/main/Week5/platformer-canyon.png)

Here they switch from a treacherous plateau highland in the first half of the level, down to a safer and more lucrative lowland, via a zig-zagging switchback:

![Descent example](https://github.com/DMGregory/DIGM5010/blob/main/Week5/platformer-descent.png)

Here they offer multiple routes through both the beginning and end of the level, for a variety of possible playthroughs:

![Backtrack example](https://github.com/DMGregory/DIGM5010/blob/main/Week5/platformer-doublenonlinear.png)

These are still rare gems among a lot of more generic levels, and the occasional flat runway with no challenges between start and end, so there is still much more work to do. But as a proof of concept, this gives me confidence that **path-first generation is a promising research direction**.

[I reached out on Twitter to Dr. Michael Cook](https://twitter.com/D_M_Gregory/status/1453500432614051841), the author of the original explorable explanation I'd set out to replicate in Week 4, and got some leads into others who have investigated similar directions, which I will be adding to my reading list:

 - [Leveraging Multi-Layer Level Representations for Puzzle-Platformer Level Generation](https://www.aaai.org/ocs/index.php/AIIDE/AIIDE17/paper/viewFile/15846/15231)

 - [Procedural Level Generation using Multi-Level Representations with MdMCs](http://www.cig2017.com/wp-content/uploads/2017/08/paper_9.pdf)

 - [Generating Lode Runner Levels by Learning Player Paths with LSTMs](https://arxiv.org/abs/2107.12532), which references...
     -  [Exploring Level Blending across Platformers via Paths and Affordances](https://arxiv.org/abs/2009.06356v1)
     -  [Learning player tailored content from observation: Platformer level generation from video traces using lstms](https://www.aaai.org/ocs/index.php/AIIDE/AIIDE16/paper/viewPaper/14069)

 - [How to Make Insane, Procedural Platformer Levels](https://www.gamedeveloper.com/design/how-to-make-insane-procedural-platformer-levels) (Cloudberry Kingdom)

**Next Steps** I'd like to investigate include:

- **Using a pathfinding algorithm** like A* rather than a Markov Chain to generate more controllable/less chaotic paths.

- **Incorporating "cell structure"** from [this paper](https://github.com/DMGregory/DIGM5010/wiki/Literature-Review-2#compton-procedural-level-design-for-platform-games) so that these perceived themes and level design traits can be deliberately crafted, rather than arising only by emergent luck.

- Opening this up to **mixed-initiative creation**, where after a path has been authored or generated, a designer can edit the path/geometry and adapt the surrounding level to support this change. I think using a path graph rather than a sequence of beat windows may make this interaction easier to support and more flexible than the scheme used by [Tanagra](https://github.com/DMGregory/DIGM5010/wiki/Literature-Review-2#smith-tanagra---mixed-initiative-level-design), for example.

Since the solution is already over 800 lines of code (with comments), I think it would also benefit from porting over to StackBlitz so that I can break up the code into modules for better maintainability.

That's all for this week. [Try the generator live online!](https://codepen.io/DMGregory/pen/dyzNBeo?editors=1111)


----

**Edit:**

I noticed a rare bug that could occur in the generator as a result of allowing jumps to proceed diagonally, without passing through the orthogonally-connected cell on either side. Because neither of these "shoulder" cells of the bend get checked or reserved, they could both get filled with solid platform, either before or by a later process. This would occasionally lead to a jump going through the zero-width point where two diagonally adjacent tiles of platform meet.

I added an extra reservation for the "upper" of the two shoulders to keep this clear, so now the jump example from above would look like this:

```
   n.u
  n^ vu  n.u
  j   V n^ __.u
___   | j  ## vu
###   ___      Vu
      ###       ___
                ###
```

This prevented rare unsolvable levels, but also increased the failure rate of the generator, and resulted in somewhat less varied and interesting levels (fewer aerial platforms can spawn because of the extra reservations blocking them). So for my next iteration, I'll need to look into more permissive ways to generate passable diagonal arcs without overly restricting nearby platform-building.

In this update, I also added a chance to widen single-block-wide plateaus, to make the levels a bit less fiendish. 😉