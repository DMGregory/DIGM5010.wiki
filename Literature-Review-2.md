# Wave Function Collapse

## Bucklew: Wave Function Collapse in 'Caves of Qud'

Bucklew, Brian. "Math for Game Developers: Tile-Based Map Generation using Wave Function Collapse in 'Caves of Qud.'" Presentation at The Game Developers Conference (GDC), San Francisco, California, USA: March 18-22, 2019. [https://www.gdcvault.com/play/1025913/Math-for-Game-Developers-Tile](https://www.gdcvault.com/play/1025913/Math-for-Game-Developers-Tile)

- Presenter: developer at Freehold Games, experience in developing roguelike games, collaborated on articles for Procedural Generation in Game Design, Procedural Storytelling in Game Design. Worked on Caves of Qud: first commercial use of Wave Function Collapse.

- Emphasizes benefit of getting many distinct types of maps using one primary algorithm with different data, rather than bespoke algorithms for every case.

- Focuses on "Texture Mode" of WFC with small (8x8 - 16x16) images, rather than "Tile Mode" more often seen in game level generation applications of WFC.

  - (From Q&A) Larger images tend to have diminishing returns - repeat a lot of the same features you find in smaller images, but at higher generation cost.

  - Instead of specifying final appearance, each colour in the training image represents a **semantic label**. Eg. "wall" / "empty" / "interior".

    "Interior" vs "Exterior" semantic is necessary for the algorithm to produce closed shapes, rather than meandering walls that never enclose anything. Each label/colour can improve control.

    *(This means some **non-local information** can be encoded as a semantic label)*

  - Subsequent pass assigns visual tiles that match semantic label: appropriate wall corners, furniture in interior regions but not exterior, etc.

- Advantages of WFC for their needs:

  - **Data-driven**: can produce many distinct styles of map from the same algorithm, just fed different data, rather than needing to develop bespoke generator code for each variation.

  - "**Easy training inputs**" - "can be easily created in tools like mspaint"

  - "Arbitrarily large output textures that are **locally similar** to the input" / "Big **complex outputs from simple inputs**"

- **Problems when applied to map design**, and ways to address them with **multi-pass** technique:

  - **Homogeny** - "It just goes on forever in every direction, there is no inherent large scale structure"

    Solved with a **segmentation** phase, designating geometric regions of the map as eg. field, village, castle. Then WFC is run with a specific input image/parameters to fill each region. Results in "high level graph that's more interesting than homogenous output" with highly varied internal structures.

  - **Overfitting** - with too much detail/too many labels/colours, the algorithm tends to reproduce copies of the input image with minor or no variations.

    (From Q&A) Could compensate with larger training image with more variety, but at cost in difficulty of authoring and runtime performance. *(Could this be compensated with an extension of segmentation strategy, using WFC to lay down a medium-scale segmentation, then a second pass to determine the final labels within that?)* *(Update: yes. Tessera paper below demonstrates this with an example of medium-scale generator creating the street grid for a city, smaller-scale generator filling in buildings in each block)*

    Solved with **post-process**. Simple WFC input generates overall architecture, lacking detail or logical connections. Then a connected component search identifies isolated islands, and **A\* is used to plan paths** between islands, cutting doors and corridors as needed to make the map **navigable**.

   Other post-processes included flood-filling from the exterior to turn a set of walls into excavated tunnels or a half-buried ruin.

  - (From Q&A) Challenging to get **control over gameplay characteristics of spaces** (eg. having the right amount of open space for combat AI).

    Philosophy of Caves of Qud to "let our generators run wild", and gameplay about exploring found, ruined environments, made this less of an issue. Team was also comfortable with procedurality, not attached to high-control, discrete level design techniques.

    Speculates that "Tile Mode" may be better suited to games that need more control / design workflows centered around prefabs.

  - (From Q&A) Adding more constraints (like limits on repeated tiles) tends to lead to lots of problems / generation failures.

- *(Seems to show WFC is strong when you don't care that much about the particulars, but just want a certain overall character/texture. Problems arise when trying to impose logical / gameplay requirements - this could be a gap to address, maybe by building on the multi-stage techniques outlined in the talk)*

## Cheng: Controllable Wave Function Collapse

Cheng, Darui, Honglei Han, and Guangzheng Fei. “Automatic Generation of Game Levels Based on Controllable Wave Function Collapse Algorithm,” 37–50, 2020. https://doi.org/10.1007/978-3-030-65736-9_3.

- Outline problems with main families of PCG: *(Gaps!)*

  - "**Constructive** algorithms use fixed algorithms to generate game content at once without testing and
may generate results that are **beyond human control** as well as **unusable**." (p.2)

   - **Search-based** algorithms require an evaluation function that can assess the quality of a level *(a lofty goal as mentioned in other papers)* and the generate-test-repeat loop has low efficiency.

   - "All **machine learning** methods have a common defect that they all need a **large dataset for training**, but this is not practical in the field of games." (p.2) And a single dataset representative for one game does not help in developing content for a new game with its own distinct style.

   - Argues that **constraint-solving** paradigm helps guarantee playability requirements are met, and gives more means for control.

- Walks through method to derive allowable adjacency constraints from tile symmetries and rotations, and handle the resulting explosion of constraints efficiently. *(Hopefully I'll use a library with this built-in, but could be useful if I need to roll my own. This proposal is still based on a manually-authored tile definition file instead of a more designer-friendly approach like the one in Tessera, below)*

- Adds global minimum and global maximum constraints for the number of instances of particular tiles. Their global min is really pre-placement.

- Adds multiple layers of generation, where selections can be forbidden on an "item" layer based on the collapse of the corresponding site in the "tile" layer below. *(Can this go both ways? Can a decision on the item layer inform tile selection? Or do they need to occur sequentially?)*

- Adds distance constraints, specifying a min & max for how close an enemy may spawn to a chest. *(It's not clear how this is implemented into the algorithm - do they propagate a distance field, or check a custom condition when trying to place an enemy/chest?)*

- Applies a "Turing Test" style of evaluation: build a corpus of human-designed and algorithmically-designed levels, and use a survey to measure how frequently a respondent can correctly categorize the levels. *(This gives another way I can evaluate my work too)*

## Karth: Constraint Solving in the Wild   

Karth, Isaac, and Adam M. Smith. “WaveFunctionCollapse Is Constraint Solving in the Wild.” In Proceedings of the 12th International Conference on the Foundations of Digital Games, 1–10. Hyannis Massachusetts: ACM, 2017. [https://adamsmith.as/papers/wfc_is_constraint_solving_in_the_wild.pdf](https://adamsmith.as/papers/wfc_is_constraint_solving_in_the_wild.pdf).

- Documents Wave Function Collapse algorithm as a “**craft practice**” approach to constraint solving originating outside the mainstream academic study. 
- Authors
  - Ph. D. student and game designer [Isaac Karth](https://www.linkedin.com/in/isaackarth) interested in interactive narrative.
  - Adam M Smith. Ph. D., an Assistant Professor of Computational Media with a background “the interdisciplinary space between game design, design studies, computational creativity, and symbolic AI.” ([per his website](https://adamsmith.as/))

- Defines WFC as an **“example-driven” constraint satisfaction** algorithm implementing “a non-backtracking, greedy search method” (p.1)
  - "constraint solving is mostly overlooked for the purposes of content generation." (p.3) *(A potential gap to investigate further?)*
  - Builds on **knowledge representation** and **search** *(What are ways we can represent knowledge about levels? Could new representations yield novel generators?)*

  - “artifacts are characterized in terms of their local patterns on a regular grid” (p.2) / "unique local patterns in the input" (p.3)

    *(Is regularity necessary? [Oskar Stålbergs's work](https://twitter.com/OskSta/status/1151137783785771008) demonstrates [bending regularity in a grid](https://twitter.com/OskSta/status/1448039167057879048), but could we break it to handle completely arbitrary graphs?)* *(Update: [yes, this gap has been addressed](https://www.jstage.jst.go.jp/article/transinf/E103.D/8/E103.D_2019EDP7295/_pdf))*

  - "The goal of an algorithm for solving CSPs (a solver) is to find a total assignment (an assignment for every variable) such that no constraints are violated" (p.3)

    *(This reminds me of ["Benign Violation Theory"](https://humorresearchlab.com/benign-violation-theory/), where humour is thought of as the intersection of something that threatens beliefs about the world, while also being safe/acceptable. Could a generator have a "sense of humour" and occasionally **deliberately violate constraints in a "benign" way**, breaking the rules to make something surprising and enjoyable? Where's the line between splitting at the seams and cracking a joke?)*

  - Supporting components:
    - **Heuristics** to "aid the selection of a promising variable to select next" (minimum entropy in WFC case), "aid the decision of a promising value to assign"
    - "**[C]onstraint propagation** methods do additional bookkeeping in order to prune away values from domains that would lead to dead-ends later." (p.3)

    *(Could exploring alternative heuristics or propagation methods lead to interesting new behaviour?)*

  - Includes detailed walkthrough of the algorithm *(that may be useful in implementing new variants)*

    - *(I notice selection of a single tile during collapse is "weighted by pattern frequency in the source data" overall - not frequency within neighbourhoods that look like this one - could this unnecessarily homogenize outputs?)*

    - Minimum entropy heuristic "avoids ruling out (potentially extremely rare) legal total assignments" (p.6)

      Possible alternative: least constraining value (LCV) - what choice leaves the most *other* choices for other (nearby?) sites?

- Notes distinguishing characteristics and advantages of WFC:
  - **Incremental operation** that allow humans to see and draw insights (and excitement) from how it works or work in conjunction with it in a mixed-initiative fashion.

    Quotes [Gumin’s readme on the original WFC repo](https://github.com/mxgmn/WaveFunctionCollapse/): “I noticed that when humans draw something they often follow the minimal entropy heuristic themselves. That’s why the algorithm is so enjoyable to watch.”

  - Stitching whole blocks of content together without blending allows “**preserving gameplay semantics** demonstrated in the source” (p.2) “[E]ach N × N pattern in the output could be traced to a pattern in the input” addressing limits Gumin found applying style transfer to level generation.

    "Constraint based PCG methods are often associated with making **strong guarantees about outputs** as well as having the cost of those guarantees paid in unpredictability of total running time." (p.3)

  - Example based operation “**data-driven** and thus **accessible to non-programmers**” (p.2)

    "One of the benefits of WFC that Caves of Qud has demonstrated is that the simple inputs mean that it is much easier for the entire team to experiment with the generator" (p.5)

     "patterns appear with a similar distribution in the output as are found in the input" (p.7)

 - Re-implements a WFC-like algorithm in an Answer Set Programming form to be solved with Clingo to **investigate effects of variations**.

   - Find that **disabling the minimal entropy heuristic** does not increase the rate of conflicts: "This suggests that the **strength of WFC comes from constraint propagation** (removing bad choices from variable domains before they are considered for assignment) rather than the entropy heuristic." (p.8)

     But randomly selecting the next site to assign does extremely poorly, so choosing sites adjacent to already-assigned sites appears to be important.

   - Under global constraints (like requiring that every input pattern appear in the output), many more conflicts arise, but adding backtracking helps overcome this. 

     The authors speculate this will be **necessary for maintaining gameplay semantics like reachability**.

 - *(Includes links to [general purpose Answer Set Programming solvers like Clingo](https://www.cs.uni-potsdam.de/~torsten/hybris.pdf) and [guides for building your own solvers](https://www.scholars.northwestern.edu/en/publications/rolling-your-own-finite-domain-constraint-solver-2) that may be useful as I implement my experiments.)*

## Newgas: Tessera - A Practical System [for WFC in Unity]

Newgas, Adam. “Tessera: A Practical System for Extended WaveFunctionCollapse.” In The 16th International Conference on the Foundations of Digital Games (FDG) 2021, 1–7. Montreal QC Canada: ACM, 2021. https://doi.org/10.1145/3472538.3472605.

- Presents "Tessera", a commercial plug-in for the Unity game engine that makes it easier to use WFC for common game development needs.

  - Built on top of [DeBroglie, an open-source C# library implementing WFC](https://github.com/BorisTheBrave/DeBroglie) with updates to use the [Arc Consistency 4 algorithm](https://www.boristhebrave.com/2021/08/30/arc-consistency-explained/), including support for **backtracking** and **user-defined constraints**. *(If I use an off-the-shelf WFC implementation, I should try this one or others that make these improvements)*

- Defines **search-based PCG**: "a large space of possible outputs is filtered by criteria specifying what is desirable." and WFC as "The key idea is an extension of standard constraint solvers with a "minimal entropy heuristic" that randomly directs the solver’s search in a way that follows a user-specified frequency distribution without compromising the efficiency of the search procedure." (p.1)

  *(Interesting that this seems to credit the minimal entropy heuristic as key to WFC's innovation over standard constraint solving/propagation, while Karth's experiements suggest any heuristic that tends to collapse adjacent tiles does OK, and credits its constraint propagation scheme.)*

   "WFC quickly met with a lot of interest, due to being simple to implement and **understand** while producing high **quality results without a complex set of configuration**." (p.1) "WFC occupies a "sweet spot" in that it is powerful enough to produce a wide range of effects, but simple enough that it is comprehensible to users, and doesn’t require using a constraint programming language to control." (p.6)

- Identifies shortcomings that resonate with the other sources I've read:

  - **Local similarity** - looking only at nearby tiles creates "a **homogenous** look that is suitable for textures, but looks bland and **uninteresting when applied to level design**." (p.2)

  - **Inconvenience of sample-based input** - in contrast to Bucklew's enthusiasm, Newgas finds this is mainly good for prototyping. Increasing complexity demands exponentially more sample material to cover desired combinations.

    Also notes difficulty of authoring the XML configuration file format the original WFC implementation uses for specifying tile adjacencies, and how most tools/developments have discarded this format.

  - **Difficulty of control** - few parameters makes it easy to get WFC up and running, but gives you few options to tailor it to specific game/level needs, or integrate it with content from a different source.

    *(It does briefly mention a clever form of control employed by Oskar Stålberg's Bad North: selecting a subset of tiles to use for each island to give a sense of visual consistency. This reminds me of Dormans's suggestion of selecting between "registers" of shape grammar symbols)*

  - **Weakness of original propagator** - slower and less reliable than modern solvers. Addressed by switching to Arc Consistency 4.

- Benefits introduces by Tessera:

   - Integrated into a common game development engine with a friendly interface, less complex to use that raw DeBroglie library. Tool is "opinionated" - supports only tile mode of WFC, in a specific data model. *(I'm seeing a theme where narrowing the domain of a tool makes it easier to use within that domain)*.

   - **Backtracking** when contradictions are encountered, rather than restarting from scratch.

   - Allowable **tile adjacencies** are specified by **painting coloured labels** onto grids on the edges of tiles. Users can configure which colours can pair with which other colours to implicitly define many-to-many relationships. Labels can be painted either symmetrically or asymmetrically to automatically handle matching rules for rotated/mirrored tiles. This scales better to large tilesets.

    Chosen 3x3 label grid is a superset of labels needed for common tiling systems including Wang Tiles, Marching Cubes, and "The Blob", so workflows/tilesets following any of those conventions are supported.

  - Supports **pre-placed tiles** and **zones constraining the selection** of tiles within their bounds. This lets the generator inter-operate with multi-stage generation (say a first pass that places key tiles or constraint zones, and a second pass that fills the details).

  - Supports making **modules that are larger than a single tile**/feature slot. Internally these are divided into component tiles with constraints that ensure they only ever occur as a matched set, never alone.

  - Supports **arbitrary grids of quads or triangles**, including curved meshes.

  - Supports **constraints** to ensure "path" tiles form a single connected component, have no loops or have no non-looped sections, and a "parity" constraint to help detect contradictions in paths earlier to speed up backtracking. These use Tarjan's algorithm *(In case I want to use these tricks in my own solver 😁)*

  - **Assists debugging**: "A common problem with constraint-based generation is when the generation fails, there is **no clear explanation** for what caused the issue." (p.6). Tessera logs the location of the contradiction, and can generate a "minimized set of tiles that cause the issue to occur" to help guide problem-solving. Backtracking can also help visualize the problem and how the algorithm is getting snared.

- *(Main takeaway here is that user-friendliness of a generator is key, and this example gives a lot of cues for what kinds of workflow supports solve problems that matter to game developers, which I can use to aid the design of my own generators. If I work in Unity, it may well be worth purchasing this asset to build on top of, rather than reinventing the wheel.)*

  Concedes "**Controllability remains an issue**, even with Tessera’s modifications, and we hope future research will streamline the experience for users even further." (p.6) *(Gap: what new forms of control could help designers work with this kind of tool?)*

## Sandhu: Enhancing Wave Function Collapse

Sandhu, Arunpreet, Zeyuan Chen, and Joshua McCoy. “Enhancing Wave Function Collapse with Design-Level Constraints.” In Proceedings of the 14th International Conference on the Foundations of Digital Games, 1–9. San Luis Obispo California USA: ACM, 2019. https://doi.org/10.1145/3337722.3337752.

* Highlights major hurdle in applying constraint solving to design tasks: "Techniques such as constraint satisfaction and ASP for PCG **requires the developer to have a deep understanding** of how these techniques work. In comparison to stochastic techniques, constraint satisfaction requires more information about the design space. The developer **must know how to encode the design knowledge into the system** which can slow down the process entirely." (p.1)

  Suggests WFC succeeds by **giving designers an intuitive means to bridge this gap**, by providing examples / permissible tile matches, rather than learning to code in ASP.

* Unlike other descriptions of the algorithm, this paper puts emphasis on the tiles that have been removed/"banned" from the possibility list for a given site.

* Proposes novel extensions to WFC to change the way it operates.

  * These mostly center around the idea of **attaching a "trigger"** to certain tile/item types, so that when the algorithm chooses to place the marked tile, it pauses WFC the normal WFC evaluation and allows some custom behaviour to modify the map or the operation of the algorithm mid-stream.

     The custom behaviour can force the algorithm to immediately collapse other tiles within a range, short-circuiting the normal minimal entropy heuristic for where to explore next. *(This might be useful for reserving some space for a particular high-entropy structure that tends to be constrained by lower-entropy content aggressively growing to fill all the space)*

     These triggered "force functions" can be used to immediately place a key nearby when a locked door/chest is placed, or vice versa, so they always occur in matched pairs. Or to forbid the placement of enemy/hazard tiles within a zone when a puzzle room tile is placed.

     More broadly, the authors suggest using this to change the weights associated with each potential tile. *(This again reminds me of Dormans' notion of progressing through "registers" of generation parameters as the dungeon is built)*

  * They also introduce a frequency counter, which can be set by the designer/generator in advance and decremented each time a particular tile is placed, forbidding further placements once it hits zero, to enforce a maximum count of that tile which will not be exceeded.

* *(While I don't expect to use the exact extensions the authors propose here, the notion of attaching triggered special behaviours into the middle of WFC seems to have legs, and could make it easier to drive certain kinds of content that would be hard to specify by constraints in advance or fix-up after it's run)*

# Generating / Maintaining Gameplay Semantics


## Compton: Procedural Level Design for Platform Games

Compton, Kate, and Michael Mateas. “Procedural Level Design for Platform Games.” In Proceedings of the Second Artificial Intelligence and Interactive Digital Entertainment Conference, 109–111. Marina del Rey, California, 2006.

- In agreement with Dormans's later paper, authors find "Rogue-like level generation can make heavy use of **relatively unconstrained, random** decisions. The playability of the level is ensured by the **constraints implicit** in the human-designed **atomic units** employed by the generator (e.g. rooms, hallway connectors, terrain tiles)" (p.1)

  By contrast, platformers are much more challenging space to generate: very small changes can make a level impossible.

  "...the playability of a platformer level is strongly determined by the relationships _between_ units, requiring that these **relationships be **
**explicitly modeled and manipulated** during level generation." (p.1)

- Like Tanagra paper that references this one, highlights importance of rhythmic actions in achieving flow state. Also notes that **rhythm can assist player** in executing their moves: in a rhythmic sequence, time and space align and players can time their jumps to the "beat".

   Includes _hierarchical_ notion of rhythm: both a pattern of repetition of beats, and a pattern of repetition of _patterns_.

- Presents 4-layer ontology for structuring platformer levels:

  - **Component** - a piece of level geometry, like a platform, or a spike trap, parametrized by dimensions and "tweaking" values.

  - **Pattern** - a sequence of components. Can be a **basic pattern** which is one component alone or repeated identically; a **complex pattern** where the repeated element changes its parameters, such as rising steps or gaps of increasing size; a **compound pattern** that alternates between two different basic patterns; or a **composite pattern** where two patterns together require solving them as a unit, like a timed hazard adjacent to a gap.

   *(Paper is light on detail here - are these patterns pulled from a designer-specified library, or emergent? How does the system recognize whether two components it chose as "basic patterns" actually constitute a "composite pattern" or unsolvable situation when placed consecutively?)*

   *(The conception of multiple pieces forming a composite challenge reminds me of [Rational Game Design](https://www.gamedeveloper.com/design/rational-design-the-core-of-i-rayman-origins-i-) method used at Ubisoft, where game elements are considered in terms of the skills they challenge - a wide gap is a "measurement" challenge and a timed hazard is a "timing" challenge" - and those challenges are varied and combined to create satisfying progression. Could a generator be RGD-aware and use this to make more intentional challenge designs?)*

  - **Cells** a linear sequence built from patterns, and...

  - **Cell Structures** graphs of non-linear or larger-scale relationships between cells, like branching and re-combining, or "Portals" *(like Mario warp pipes?)* joining separated cells.

 - *(Again the paper is light on details, and I'll be looking for follow-up that explores this in more depth. The Cell Structures concept seems like a powerful way to introduce larger-scale and non-linear organization into the level, that's lacking in other platformer generators I've seen, even later work on Tanagra. I think I can use that in a similar way to how Dormans explains using generative graph grammars in the paper below)*

 - Uses a physics model to **estimate the difficulty** of each platforming segment, by computing the **window of starting positions** for a jump that will successfully land on the next platform.

   Generates patterns using random values, evaluates difficulty, then uses a **hill-climbing algorithm** to modify chosen values to approach target difficulty.

   - Proposes using this generator adaptively in response to player progress and success/failure rate, tuning the target difficulty to maintain flow.


## Dormans: Adventures in Level Design

Dormans, Joris. “Adventures in Level Design: Generating Missions and Spaces for Action Adventure Games.” In Proceedings of the 2010 Workshop on Procedural Content Generation in Games - PCGames ’10, 1–8. Monterey, California: ACM Press, 2010. https://doi.org/10.1145/1814256.1814257.

- Argues that Role-Playing Games in the Rogue vein depend largely on character-building as their central gameplay element, so procedural techniques with proven track records in that genre can get away with lower "level design quality". *(Not sure I'd endorse the author's value judgement here, but I definitely grant it's a different problem space optimizing for different outcomes!)*

  - In contrast, action games including Platformers and Action-Adventure genre "rely on level design principles that result in **enjoyable exploration**, **flow** and **narrative structure** too. As it turns out, these principles are difficult to implement with the algorithms commonly encountered in roguelike games." (p.1)

  - Attributes this to differences of scale: decisions about digging a tunnel left/right or placing a tree are more micro, while judgements of flow or story are more macro.

    *(I'm sensing a theme in these papers of hybridizing high-level planning algorithms with a second phase of lower-level detailing to try to capture the two ends of the spectrum. I should experiment with different pairings of high- and low-level strategies)*

- Proposes a two-part method for generating Action-Adventure levels based on generative grammars.

  - First, the **mission** (sequence of tasks to complete) is generated, using a **generative graph grammar**.

    - Each node in the graph is a task the player must perform (if it's a terminal symbol in the grammar) or high-level description of a group of tasks to be unpacked (for non-terminal symbols). Each **directed edge is a dependency** - either a task that must be completed before another (like getting a key before opening a lock) or that must also occur at an immediately adjacent location (like a prize room immediately following a boss fight).

      This knowledge representation allows it to express missions with **logical structure**, and **non-linearity** where tasks in parallel branches can be completed in any order

      *(Mark Brown's [Game Maker's Toolkit: Boss Keys](https://www.youtube.com/playlist?list=PLc38fcMFcV_ul4D6OChdWhsNsYY3NA5B2) series included graphs like these for many Zelda dungeons - that could be a good **corpus** to draw from for inspiration/training material! Surely someone's already done that - I'll need to search for other papers in that vein.)*

    - Algorithm operates by taking an **designer-specified** initial graph of labelled nodes and edges, and pseudo-randomly matching it against a designer-specified collection of rules that replace the matched nodes/edges with new ones, until the result has been reduced to terminal nodes with no further matches.

    - By carefully choosing the right "alphabet" of node labels, starting graph, and replacement rules, a designer can encode proven mission design patterns into the system.

      Gives examples of "Kihon, Kihon-Kata, Kata, Kumite" teaching strategy employed in many Nintendo games, or Hollywood-style 3-act structure/hero's journey and how they can be encoded in such a system. *(I can use these patterns in generators I build 😊)*

      *(Emphasis on "**encoding**" - the resulting rules are dense in cryptic meaning. It takes careful study to work out what each rule means, and extrapolate how it will affect the generated missions. It's not obvious where to begin in building such a rule set to achieve high-level game design goals. This may be a gap: **how can this tool be made approachable** to creators who at least initially lack such deep procedural literacy?)*

    - Acknowledges "Drafting such a grammar would by no means be an easy task," and speculates about growing grammars using evolutionary algorithms. *(To do: check who's tried this as a follow-up - is there more investigation to do in this direction?)*

   - Secondly, the **space** of the level is generated to accommodate the mission, using a **shape grammar**.

     - Each symbol in the grammar is one or a collection of labelled and oriented polygon edges. Replacement rules substitute an edge with a new adjacent polygon or elaboration of the perimeter of the existing polygon.

     - In this application, these polygons can be prefab rooms / components containing exploration and traversal challenges, or spawn points for enemies and items.

     - Each terminal symbol in the mission graph corresponds to a replacement rule for the shape grammar.

     - The algorithm **walks the mission in dependency order**, and for each mission task runs a corresponding replacement rule on the developing shape, storing a reference to the new addition's corresponding mission node.

 - Describes elaborations to improve and control the outputs:

   - Influencing rule selection probabilities to create **"progressive difficulty"** or **shift between different "registers"** as the space grows.
 
   - Detecting and connecting adjacent parts of the shape to **create loops**, so the levels are not always tree-shaped.
 
   - Adding **arbitrary commands** to execute before and after a rule to modify these properties or control connections to prevent short-circuiting the intended mission sequence.

- Speculates about doing some generation on the fly **in response to play outcomes**, to balance the set of challenges presented to the player for variety, or to respond to estimates of the player's skill and preferences.

   "A feedback loop between the actual performance the player and the generation of the game offers are many opportunities." (p.7) *(Interesting gap to experiment with?)*

## Smith: Tanagra - Mixed-Initiative Level Design

Smith, Gillian, Jim Whitehead, and Michael Mateas. “Tanagra: Reactive Planning and Constraint Solving for Mixed-Initiative Level Design.” IEEE Transactions on Computational Intelligence and AI in Games 3, no. 3 (September 2011): 201–15. https://doi.org/10.1109/TCIAIG.2011.2159716.

- Motivating problem: "Making a change to a small section of a level, such as moving a single critical platform, can have a significant impact on the design and require much of the rest of the level to be modified as well" (p.1)

  "Tanagra is a mixed-initiative level design tool, operating in the domain of side-scrolling 2-D **platformer** levels, that incorporates procedural level generation to **ease this authoring burden**" (p.1)

- Design considerations for **Mixed Initiative**:

  - Tanagra's philosophy "capitalizes on the **strengths of both** human and computer designers. Tanagra’s underlying level generator is capable of producing many different **variations** on a level **more rapidly** than human designers, whose strengths instead lie in **creativity** and the ability to **judge the quality** of the generated content. The generator is able to **guarantee that all the levels it creates are playable**, thus refocusing early playtesting effort from checking that all sections of the level are reachable to exploring how to create fun levels." (p.1)

  - "We have been careful to ensure that Tanagra **does not push its own agenda** on the designer by protecting decisions made by the human so that they
cannot be overridden by the system" (p.1) "It works *with* the iterative design process by **supporting new decision**s from the designer **at any time** during creation, and rapidly regenerating sections of a level as needed." (p.2)

    - Flags unsolvable content with a red background, but does not remove it automatically, so user remains in driver's seat. (p.11)

  - Conventional PCG generator-authoring/tuning process "**unintuitive and time consuming**, with small shifts in parameters leading to radical changes in the produced content. In contrast, Tanagra provides **more direct control**..." (p.2)

    - User can draw new content, move content vertically, pin content to mark it to remain unchanged. Remainder of level morphs to adapt, while changing as little as possible.

  - Also enables "novel editing operations" - like controlling the pacing of the level, rather than influencing this only indirectly through placing individual platforms.

    - User can change the gameplay duration of a section, subdivide a section into multiple play actions, or remove a gameplay action from the timeline.

    - User can request a full regeneration of the level to see a new way of solving the same constraints.

  - Heavily search-based approaches / evolutionary algorithms "too slow for a real-time tool". (p.2) Tile-based representation helps reduce search space (p.4)

- Uses **rhythm as knowledge representation**: "each beat in the rhythm corresponds to a **single action taken by the player**. This rhythm-based representation is based on the observation that there is a rhythm and pacing of distinct player actions in many kinds of 2-D platformer" (citing [Procedural Level Design for Platform Games](https://www.aaai.org/Papers/AIIDE/2006/AIIDE06-022.pdf) and [A Framework for Analysis of 2D Platformer Levels](http://jcsites.juniata.edu/faculty/kruse/SeminarResearch/nps608.pdf) - *adding those to my list!*)

  Proposes future work in learning rhythmic patterns from players' diverse play styles, using those to help guide diversity in levels.

  - Small unit size eases authoring burden of adapting generator to new gameplay style, as compared to generators that use large prefabs. Also simplifies generator: each beat can contain at most 2 platforms separated by 1 jump. (p.8) *(Assuming a single solution path)*

  - **Geometry pattern library** provides templates for atomic units of level content that fit a single / sequence of beats / actions - like jumping over a gap or waiting a moment for a hazard to pass. These are **parametrized** so they can take a variety of forms (eg. gaps of different sizes).

   - Multi-beat patterns are chosen to mimic common motifs in games, like a rising sequence of platform jumps, or an enemy in a valley.

- Operates using **reactive planning language** ABL to choose geometry patterns for each beat, and **numeric constraint solver** Choco to find playable placement/parameter values to instantiate those geometry patterns.

  - **Delegation model**: level designer as the high-level director, ABL as assistant, Choco as assistant's assistant. 

  - **Reactive Behaviour Planning** models agent in situations that can change out from underneath them, represented by facts stored in a "blackboard".

    - Hierarchical behaviours matching certain preconditions, with higher specificity scores preferred. *(Similar to this [dialogue matching system used in Left4Dead](https://www.gdcvault.com/play/1015528/AI-driven-Dynamic-Dialog-through))*

    - Within ABL, different "manager behaviours" work in parallel to maintain different aspects of the level. Eg. matching new user-drawn tiles to existing platforms and updating their constraints to ensure they match, or searching for an existing platform to fit a beat's needs before attempting to create a new one, or detecting when a beat has too many platforms and splitting it.

    - Backtracks its latest changes when constraint solving fails.

 - **Constraint Solving** takes into account player character physics to determine reachability and duration of interaction with each geometry element.

    - Expressed as a series of constraints that force start/end of platforms and beats to align in space and in time, limit jumps to feasible ranges, or to preserve user-pinned content.

    - Determines satisfiable domains and chooses a random value within that range, to allow variety within equivalent constraints.

    - Iteratively relaxes/ignores solved constraints when old solution no longer works, to try bigger and bigger changes until it can restore playability.

- Proposes metrics for evaluating platformer: **linearity** (how closely platform centers match a straight line in linear regression), and **leniency** (weighted sum of actions demanded by each beat).

- *(Rich in citations to other papers, including **adaptive/reactive** generation during play [18]-[21], and examples of other released generators - lots to follow up on!)*

- *(Overall this model of mixed-initiative construction looks too complicated to reproduce or meaningfully iterate upon in one term, but I can take inspirations from the architecture and try to avoid the parts of the problem space that demand the full complexity shown here)*

## Summerville: Super Mario as a String

Summerville, Adam, and Michael Mateas. “Super Mario as a String: Platformer Level Generation Via LSTMs.” ArXiv:1603.00930 [Cs], March 8, 2016. http://arxiv.org/abs/1603.00930.

- Presents the use of Long Short-Term Memory recurrent neural networks for generating platformer levels, trained on a corpus of Super Mario Brothers levels, comparing different data representations.

  - Using &&machine learning** to address drawback of previous approaches to PCG, which "require the designer of the algorithm to specify either the
**rules of the generation** or a **method for evaluating** the generated levels." *(One is time consuming and requires specialized knowledge outside level design, the latter is still only hazily-understood)*

- Multiple past ML approaches treat a level as a series of characters, using **Markov chains** to learn transition probabilities. Good for **local coherence** but struggles with global coherence. Using longer histories explodes the combinatoric space, so learning is sparse and needs a huge corpus to fill in.

   *(I note most examples look at the level artifact as the thing to learn - platforms, tiles, or vertical slices of tiles - rather than the player movement paths it affords. Is this a gap, or are these so equivalent that sticking to the level is simpler, or does the movement path present other problems? I think I want to experiment with this...)*

     - Useful summary of the trade-offs in different formulations of the problem. Columns: good semantic sorting of sky tiles at the top, ground tiles at the bottom, but harder to generalize - set of possible columns much larger than set observed in corpus. Tile-to-Tile: generalizable, but needs help distinguishing semantics of low versus high tiles, such as learning different chains for different heights or using hierarchical Markov Chains.

       These models don't guarantee playability - quotes 50% playability rate for one. *(Not bad if the generator/evaluator is fast - just run it a bunch of times!)* 

       Notes use of **Monte Carlo Tree Search** to guide Markov Chain construction for playability. Pro: adds room for tuning parameters to control outcomes. Con: may bias generation away from representative examples of learned corpus.

  - **Clustering** can identify common groupings of tiles and their relative placements - learns structure over longer ranges than Markov Chains. *(Need to check out Guzdial & Riedl on this, Londoño & Missura on graph grammars and semantic connections)*

- **LTSMs** are neural networks with particular "cell" arrangements that can store and reproduce a signal value until signalled to "forget". The paper documents the 3-layer, 512-cell-wide architecture they used and the Torch7 training and Dropout anti-overfitting methods employed.

  - Used encoding that distinguishes "?" blocks based on their contents, but does not distinguish most solid blocks. 

    *(Curiously, they distinguish tiles like the column supporting a Bullet Bill Shooter - it seems like they could just treat this as "solid" and then "reskin" it in a post-process since it has such a predictable relationship to the Shooter tile above it, not something you really need a neural net to focus on. Does the presence of the column lower down have a big influence on tiles in its neighbourhood? Similarly for the left/right sides of pipes - I'd have thought the memory feature would be enough to only ever place two / an even number in a row, and a post process could unambiguously sort them into left and right sides. I should check Snodgrass & Ontañón 2014 to find out where this fails.)*

- Evaluates the difference between 3 different implementation decisions, in all 8 possible combinations:

  - **Order to evaluate** the level as a 1-dimensional string: read each column bottom-to-top, or snake down the 1st column, up the 2nd, down the 3rd...?

    Scanning across would unnecessarily strain memory since levels are much wider than they are tall. Bottom-to-top helps propagate information from lower regions which are usually more dense with meaningful tiles in Mario corpus. Inserts special characters in the string to indicate column transitions. Snaking path doubles training set by alternating which direction the snake starts.

    *(This surprised me! I thought that treating a level as 1D would necessitate sequencing it along the play path, and that important adjacencies would be lost if you ran up a column before returning to the platform tile immediately to the right. LTSM's ability to use memory for spatial reasoning is impressive!)*
    
  - Whether to include **depth of the column** within the level progress as an input, to try to capture ramping of intensity or other large-scale structure. Encoded as 1 extra special character every 5 columns.

  - Whether to include **path information** - "In what we consider to be a novel contribution to the field of machine learned procedural level generation" *(I was wondering when this would come up!)* A* used to mark cells a simulated player plays through, considering multiple paths up to 10 tiles from optimal.

    This choice had the greatest impact on performance (~2x) in correctly generalizing training data to predicting evaluation data. *(This bodes well for my thinking so far about potential generators centered around player path information - I should definitely explore more in this vein)*

    Using snaking and column depth _worsened_ performance, _unless_ path information was _also_ present, in which case all three together had the best performance out of all 8 combinations. *(This is a good lesson to test combinations of changes in a generator - testing each change in isolation may prove misleading, and miss effective synergies between techniques)*

- Uses a larger set of metrics for comparing similarity of output with the input corpus. In addition to _playability_, _linearity_, and _leniency_, the percentage of space taken up by _empty space_, _negative space_ (reachable empty space), _"interesting"_ tiles (not simply solid/empty), and the _optimal path_ are also considered, as well as the _number of jumps_ and how many of those are _"meaningful"_ (induced by an enemy/gap, not a step/power-up).

   Using snaking, path and column depth information allowed generator to reach a 97% playability rate - substantially higher than previous ML solutions (66%) or even human authored systems from a 2011 competition (94%). Generators also successfully learned to output exactly 16-tile columns without fail.

  "until we are able to train a system to **analyze a level for how good it is or how fun it is **(which seems a lofty AI-complete goal), such metric-based evaluation must be supplemented with an **informal analysis of example** generated levels to verify that the metrics actually correspond to human perceptions of high-quality levels" (p.8)

  *(Subjectively, the generator does a good job of capturing a sense of "motifs" - areas with a lot of tubes, or stair structures, or jumps between aerial platforms. But does do some bizarre things like overhanging stairs over pits or burying enemies in pot holes)*

  *(Data tables and visualizations here give some solid examples for ways I can evaluate and present findings about my own generator experiments)*



# Evaluation

I'd initially thought of side-scroller/platformer generation as a kind of "solved problem" that might not have room for me to do new interesting things, so I focused most of my initial reading list toward top-down or 3D environments and other spaces I perceived as more rich/complex. But as I got deeper into the reading I can see there are still unsolved problems here and techniques that might not have been explored, so I want to pursue that more deeply.

## Gaps

- General PCG / WFC

   - There's a tension between micro-scale generation that produces local variety that's homogenous in the big picture, and macro-scale generation that can produce a meaningful big picture that's lacking in specifics.

     - The micro can be trained in an example-based way using algorithms like WFC, but needs help meeting gameplay goals we care about like navigability.

       -> *Are there ways to power up a micro-level generator to do better at supporting medium-scale gameplay features?*

       -> *Are there more natural/direct ways for designers to shape and influence the generator than creating lots of example content?*

     - The macro can be authored with models like grammars or reactive planning behaviours, but the authoring process is laborious and difficult or requires specialized knowledge unfamiliar to game & level designers. 

       -> *Are there ways to help designers express high-level goals or train good models indirectly?*

   - Rule-based systems tend to have perceived regularity.

       -> *Are there ways to deliberately surprise the player by occasionally bending/breaking some rules?*

- Platformers

   - Within platformer generation, many of the techniques I've found focus on strict left-to-right progression, with limited support for multiple (or secret) paths, or right-to-left detours.

      -> *Can I extend this work to delve deeper into the multi-directional or non-linear flows of eg. Sonic levels?*

   - Most platformer generators I've studied so far are fully unsupervised, and controlled only through a learned corpus or painstakingly authored abstract rules. The main mixed-initiative approach I've found (Tanagra) has high complexity and constraints on how the designer and algorithm interact.

      -> *Can I find a simpler model for modifying a generated level and collaborating with the algorithm?*

## Next Steps

I want to build on my work from [[Week 4 Dr. Cook's Generators]] to test some early ideas about using player paths as the basis for generation. This could dovetail with our work in Week 5 on Markov Chains. I'd like to try generating one or more play paths using a simple Markov model and then generating level geometry to support that path, to see if this direction could have legs to stand on.

From there, I can investigate improved ways to learn/generate/control the initial play paths, improved ways to generate fitting geometry, and ways that a user could locally modify the play paths while maintaining a playable level.