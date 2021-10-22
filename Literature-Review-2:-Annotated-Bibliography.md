# Wave Function Collapse

## Bucklew: Wave Function Collapse in 'Caves of Qud'

Bucklew, Brian. "Math for Game Developers: Tile-Based Map Generation using Wave Function Collapse in 'Caves of Qud.'" Presentation at The Game Developers Conference (GDC), San Francisco, California, USA: March 18-22, 2019. [https://www.gdcvault.com/play/1025913/Math-for-Game-Developers-Tile](https://www.gdcvault.com/play/1025913/Math-for-Game-Developers-Tile)

- Presenter: developer at Freehold Games, experience in developing roguelike games, collaborated on articles for Procedural Generation in Game Design, Procedural Storytelling in Game Design.

  - Caves of Qud: first commercial use of Wave Function Collapse.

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

    (From Q&A) Could compensate with larger training image with more variety, but at cost in difficulty of authoring and runtime performance. *(Could this be compensated with an extension of segmentation strategy, using WFC to lay down a medium-scale segmentation, then a second pass to determine the final labels within that?)*

    Solved with **post-process**. Simple WFC input generates overall architecture, lacking detail or logical connections. Then a connected component search identifies isolated islands, and **A\* is used to plan paths** between islands, cutting doors and corridors as needed to make the map **navigable**.

   Other post-processes included flood-filling from the exterior to turn a set of walls into excavated tunnels or a half-buried ruin.

  - (From Q&A) Challenging to get **control over gameplay characteristics of spaces** (eg. having the right amount of open space for combat AI).

    Philosophy of Caves of Qud to "let our generators run wild", and gameplay about exploring found, ruined environments, made this less of an issue. Team was also comfortable with procedurality, not attached to high-control, discrete level design techniques.

    Speculates that "Tile Mode" may be better suited to games that need more control / design workflows centered around prefabs.

  - (From Q&A) Adding more constraints (like limits on repeated tiles) tends to lead to lots of problems / generation failures.

- *(Seems to show WFC is strong when you don't care that much about the particulars, but just want a certain overall character/texture. Problems arise when trying to impose logical / gameplay requirements - this could be a gap to address, maybe by building on the multi-stage techniques outlined in the talk)*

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

    *(Is regularity necessary? [Oskar Stålbergs's work](https://twitter.com/OskSta/status/1151137783785771008) demonstrates [bending regularity](https://twitter.com/OskSta/status/1448039167057879048), but could we break it to handle completely arbitrary graphs?)*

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


# Generating Meaningful Gameplay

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

# Evaluation

## Gaps

- There's a tension between micro-scale generation that produces local variety that's homogenous in the big picture, and macro-scale generation that can produce a meaningful big picture that's lacking in specifics.

  - The micro can be trained in an example-based way using algorithms like WFC, but needs help meeting gameplay goals we care about like navigability.

    -> *Are there ways to power up a micro-level generator to do better at supporting medium-scale gameplay features?*

  - The macro can be authored with models like grammars, but the authoring process is laborious and difficult. 

    -> *Are there ways to help designers express high-level goals or train good models indirectly?*

- Rule-based systems tend to have perceived regularity. Are there ways to deliberately surprise the player by occasionally bending/breaking some rules?