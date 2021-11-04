# Abstract

Models of possible player paths (or "play traces") through a level have a long history in procedural content generation in games. Most prominent is the use of A* search to evaluate the playability of a finished level; during generation to accept or reject each new addition based on its playability or difficulty, as estimated by the window of feasible paths it affords (Compton and Mateas 2006); or as a post-process to correct a completed level, adding potential paths where they are missing (Bucklew 2019). In these conventional uses, the level geometry is at least _tentatively_ chosen first, _then_ a path is sought to solve it. This **limits the ways that information or design direction about play behaviour** can influence the generation, requiring complex and often non-intuitive rules and heuristics be used for the initial selection (Fisher, 2012).

Work in PCGML (Procedural Content Generation via Machine Learning) has identified that annotating a corpus of level data with synthetic player path information to generate level-and-path-hints as one combined artifact significantly improves a trained generator's success in producing playable and coherent levels (Summerville and Mateas 2016), and the feasibility of extracting human player paths from video to learn different play styles (Summerville et al. 2016). More recently, researchers have demonstrated the potential to **generate human-like play paths as their own artifact**, without initially committing to any level geometry at all, and following up by generating level content that supports that path (Sorochan et al. 2021), helping to create more coherent levels. These researchers speculate that this technique may also have the potential to support greater control over the generator output, but this remains an open research problem.

In this paper, we build on this work by **applying path-first generation to a platformer game**, including parabolic jump physics. We present a model for **generating paths that can be controlled** to match a character control physics model with reliable playability, as well as **designer-tunable metrics** for rhythm of action and non-linearity. We explore how these **paths can be steered to serve level design goals**, with suggested applications to multi-stage generation (where a planning phase lays down a broad skeleton for the path generator to realize in playable geometry) or mixed-initiative editing (where paths provide an intuitive way for a level designer to direct the generation algorithm, and a useful level of representation for making alterations and localized re-generation).

# Keywords

Procedural Content Generation, Platformer, Play Traces

# Potential Venues:

- IEEE Conference on Computational Intelligence and Games, CIG -> renamed to [IEEE Conference on Games](https://conferences.ieee.org/conferences_events/conferences/conferencedetails/51982) (21-24 August 2022, call for papers due 1 March 2022)

- [PCG Workshop](http://pcgworkshop.com/) Workshop on Procedural Content Generation, held in conjunction with the [International Conference on the Foundations of Digital Games](http://www.fdg2021.org/)  (no dates announced yet for 2022)

- [PROCJAM](https://www.procjam.com/) and its accompanying zine [Seeds](https://www.procjam.com/seeds/) (no dates announced yet for 2022)