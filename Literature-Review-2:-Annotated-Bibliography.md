# Wave Function Collapse

## WaveFunctionCollapse Is Constraint Solving in the Wild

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

   - Find that** disabling the minimal entropy heuristic** does not increase the rate of conflicts: "This suggests that the **strength of WFC comes from constraint propagation** (removing bad choices from variable domains before they are considered for assignment) rather than the entropy heuristic." (p.8)

     But randomly selecting the next site to assign does extremely poorly, so choosing sites adjacent to already-assigned sites appears to be important.

   - Under global constraints (like requiring that every input pattern appear in the output), many more conflicts arise, but adding backtracking helps overcome this. 

     The authors speculate this will be **necessary for maintaining gameplay semantics like reachability**.

 - *(Includes links to [general purpose Answer Set Programming solvers like Clingo](https://www.cs.uni-potsdam.de/~torsten/hybris.pdf) and [guides for building your own solvers](https://www.scholars.northwestern.edu/en/publications/rolling-your-own-finite-domain-constraint-solver-2) that may be useful as I implement my experiments.)*


