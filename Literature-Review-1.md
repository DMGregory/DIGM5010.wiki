# Topic Area / Keywords:

- **Procedural Content Generation (PCG) for Games**

  The practice of **creating or elaborating content for video games **- such as equipment, levels, missions, characters, stories, etc. - through the use of **algorithms**. This can take place at runtime, such as in "Roguelike" games where new challenges are generated for players on every playthrough, or at edit time, where designers generate a corpus of content and select from it what to include in the game, or as a starting point that the designer then builds upon, or to fill in parts of the content, such as scattering vegetation and props around a manually-authored level.

- **Mixed Initiative Interaction**

  A paradigm of **human-computer interaction** and AI in which human users and computer algorithms **collaborate** to produce an output. Rather than humans initiating every action, the system can also take initiative, such as proposing options for the human users to choose between, or "replying" by completing or continuing the work initiated by the user. This sits between full manual creation where a human must author every aspect of the output, and full generativity where an AI produces a complete work without supervision/intervention - here the AI can act like a **peer or assistant**, **amplifying** what human users can accomplish alone.

- **Generative Graph Grammar**

  A procedural generation technique that models the content to be generated as a collection of **nodes connected by edges** representing relationships (such as proximity or sequence). A designer authors **rewriting rules** that allow certain patterns of connected nodes to be replaced or elaborated with other patterns - such as describing how a **high-level outline** like "start -> overcome obstacle -> end" can be achieved through **more concrete steps** like "start -> defeat monster -> get key -> cross pit -> unlock door -> end". This approach was popularized for game PCG by [Joris Dormans's 2010 paper Adventures in Level Design](http://www.pcgworkshop.com/archive/dormans2010adventures.pdf).

- **Wave Function Collapse (WFC)**

  An **AI constraint-solving algorithm** [originally introduced by Maxim Gumin in 2016](https://twitter.com/ExUtumno/status/781833475884277760), and inspired by analogy with quantum mechanics. Unsolved parts of the problem - commonly blank areas of the image in texture synthesis or empty regions of a video game level to be designed - are considered to be in a "superposition" of all possible states with associated probability weights. Those with the least uncertainty are pseudo-randomly "collapsed" down to one of the remaining possibilities, and the consequences of that choice are propagated through the probabilities of the remaining unsolved parts.

# Problem Statement:

Wave function collapse has generated interest in game PCG circles for its **flexibility**, and its **intuitive operation**. In contrast to many procedural techniques, watching WFC propagate recalls the way a human might solve a problem - working gradually from the parts they know and extending further in as they gain confidence about what would fit next.

It can be "art directed" by feeding it **examples**, and it can generate similar outputs from scratch, or be used in a **mixed initiative** context where it suggests completions or adaptations of a work to fit with localized changes made by the user. The algorithm's **graph-based** structure opens the possibility that it can find uses outside the regular grids of pixels or square/cubic tiles in which it's been conventionally applied. 

But as a local constraint-solving algorithm, it **struggles to incorporate large-scale features**, such as ensuring that a generated level is connected and navigable, or including semantically meaningful points of interest or landmarks, or supporting satisfying arcs of gameplay/missions within a space. This has somewhat limited its adoption so far to generating small, controlled, relatively uniform outputs like the islands in [Bad North](https://en.wikipedia.org/wiki/Bad_North) or housing blocks of [Townscaper](https://en.wikipedia.org/wiki/Townscaper), or to minor variances in layout and detail as seen in portions of [Caves of Qud](https://en.wikipedia.org/wiki/Caves_of_Qud) maps.

**It's still unclear how game designers and level designers can best work with this technology to support game content creation.**

I want to research ways this algorithm has been applied, modified, and hybridized with other techniques, and **design a novel workflow** incorporating WFC where the AI can help solve **larger scale** or more **semantically-meaningful** parts of the game level creation problem. I have a suspicion that drawing connections between generative graph grammars and WFC may prove fruitful here.

# Initial Reading List:

## Wave Function Collapse:

- Cheng, Darui, Honglei Han, and Guangzheng Fei. “Automatic Generation of Game Levels Based on Controllable Wave Function Collapse Algorithm,” 37–50, 2020. https://doi.org/10.1007/978-3-030-65736-9_3.
- Elor, Aviv, and Samantha Conde. “Exploring the Creative Possibilities of Infinite Photogrammetry through Spatial Computing and Extended Reality with Wave Function Collapse.” SSRN Scholarly Paper. Rochester, NY: Social Science Research Network, September 8, 2020. https://papers.ssrn.com/abstract=3689390.
- Gaisbauer, Werner, William L. Raffe, Jaime A. Garcia, and Helmut Hlavacs. “Procedural Generation of Video Game Cities for Specific Video Game Genres Using WaveFunctionCollapse (WFC).” In Extended Abstracts of the Annual Symposium on Computer-Human Interaction in Play Companion Extended Abstracts, 397–404. CHI PLAY ’19 Extended Abstracts. New York, NY, USA: Association for Computing Machinery, 2019. https://doi.org/10.1145/3341215.3356255.
- Karth, Isaac, and Adam M. Smith. “WaveFunctionCollapse Is Constraint Solving in the Wild.” In Proceedings of the 12th International Conference on the Foundations of Digital Games, 1–10. Hyannis Massachusetts: ACM, 2017. https://doi.org/10.1145/3102071.3110566.
- Kim, Hwanhee, Teasung Hahn, Sookyun Kim, and Shinjin Kang. “Graph Based Wave Function Collapse Algorithm for Procedural Content Generation in Games.” IEICE Transactions on Information and Systems E103.D, no. 8 (August 1, 2020): 1901–10. https://doi.org/10.1587/transinf.2019EDP7295.
- Kim, Hwanhee, Seongtaek Lee, Hyundong Lee, Teasung Hahn, and Shinjin Kang. “Automatic Generation of Game Content Using a Graph-Based Wave Function Collapse Algorithm.” In 2019 IEEE Conference on Games (CoG), 1–4, 2019. https://doi.org/10.1109/CIG.2019.8848019.
- Morris, Quentin Edward. “Modifying Wave Function Collapse for More Complex Use in Game Generation and Design,” May 2021, 62.
- Nordvig Møller, Tobias, Jonas Billeskov, and George Palamas. “Expanding Wave Function Collapse with Growing Grids for Procedural Map Generation.” In International Conference on the Foundations of Digital Games, 1–4. FDG ’20. New York, NY, USA: Association for Computing Machinery, 2020. https://doi.org/10.1145/3402942.3402987.
- Sandhu, Arunpreet, Zeyuan Chen, and Joshua McCoy. “Enhancing Wave Function Collapse with Design-Level Constraints.” In Proceedings of the 14th International Conference on the Foundations of Digital Games, 1–9. San Luis Obispo California USA: ACM, 2019. https://doi.org/10.1145/3337722.3337752.
- Scurti, Hugo, and Clark Verbrugge. “Generating Paths with WFC,” August 13, 2018. https://arxiv.org/abs/1808.04317v1.

## Generating Larger-Scale Structures

- Beekman, L. J. D. “Procedural Location Generation with Weighted Attribute Grammars.” Info:eu-repo/semantics/bachelorThesis. University of Twente, July 2, 2021. http://essay.utwente.nl/87002/.
- Biggs, Michael, Ute Fischer, and Michael Nitsche. “Supporting Wayfinding through Patterns within Procedurally Generated Virtual Environments.” In Proceedings of the 2008 ACM SIGGRAPH Symposium on Video Games, 123–28. Sandbox ’08. New York, NY, USA: Association for Computing Machinery, 2008. https://doi.org/10.1145/1401843.1401866.
- Dahlskog, Steve, and Julian Togelius. “Patterns as Objectives for Level Generation.” ACM Digital Library, 2013. http://urn.kb.se/resolve?urn=urn:nbn:se:mau:diva-16753.
- Dormans, Joris. “Adventures in Level Design: Generating Missions and Spaces for Action Adventure Games.” In Proceedings of the 2010 Workshop on Procedural Content Generation in Games, 1–8. PCGames ’10. New York, NY, USA: Association for Computing Machinery, 2010. https://doi.org/10.1145/1814256.1814257.
- Giacomello, Edoardo, Pier Luca Lanzi, and Daniele Loiacono. “Searching the Latent Space of a Generative Adversarial Network to Generate DOOM Levels.” In 2019 IEEE Conference on Games (CoG), 1–8, 2019. https://doi.org/10.1109/CIG.2019.8848011.
- Green, Michael Cerny, Ahmed Khalifa, Athoug Alsoughayer, Divyesh Surana, Antonios Liapis, and Julian Togelius. “Two-Step Constructive Approaches for Dungeon Generation,” June 11, 2019. https://arxiv.org/abs/1906.04660v1.
- Gutierrez, Jake, and Jacob Schrum. “Generative Adversarial Network Rooms in Generative Graph Grammar Dungeons for The Legend of Zelda.” In 2020 IEEE Congress on Evolutionary Computation (CEC), 1–8, 2020. https://doi.org/10.1109/CEC48606.2020.9185631.
- Guzdial, Matthew, and Mark Riedl. “Learning to Blend Computer Game Levels,” March 8, 2016. https://arxiv.org/abs/1603.02738v1.
- Huack, Eduardo, and Claus Aranha. “Automatic Generation of Super Mario Levels via Graph Grammars.” Accessed September 29, 2021. https://ieeexplore.ieee.org/abstract/document/9231526/.
- Jain, Rishabh, Aaron Isaksen, Christoffer Holmga, and Julian Togelius. “Autoencoders for Level Generation, Repair, and Recognition,” 2016, 9.
- Liu, Yufeng, Xiaoqin Zeng, Yang Zou, and Kang Zhang. “A Graph Grammar-Based Approach for Graph Layout.” Software: Practice and Experience 48, no. 9 (2018): 1523–35. https://doi.org/10.1002/spe.2588.
- Osborn, Joseph C., Brian Lambrigger, and Michael Mateas. “HyPED: Modeling and Analyzing Action Games as Hybrid Systems.” In Thirteenth Artificial Intelligence and Interactive Digital Entertainment Conference, 2017. https://www.aaai.org/ocs/index.php/AIIDE/AIIDE17/paper/view/15900.
- Sarkar, Anurag, and Seth Cooper. “Procedural Content Generation Using Behavior Trees (PCGBT).” ArXiv:2107.06638 [Cs], June 24, 2021. http://arxiv.org/abs/2107.06638.
- Shaker, Noor, Antonios Liapis, Julian Togelius, Ricardo Lopes, and Rafael Bidarra. “Constructive Generation Methods for Dungeons and Levels.” In Procedural Content Generation in Games, edited by Noor Shaker, Julian Togelius, and Mark J. Nelson, 31–55. Computational Synthesis and Creative Systems. Cham: Springer International Publishing, 2016. https://doi.org/10.1007/978-3-319-42716-4_3.
- Snodgrass, Sam, and Santiago Ontanon. “A Hierarchical Approach to Generating Maps Using Markov Chains.” Proceedings of the AAAI Conference on Artificial Intelligence and Interactive Digital Entertainment 10, no. 1 (2014): 59–65.
- Snodgrass, Sam, and Santiago Ontañón. “Learning to Generate Video Game Maps Using Markov Models.” IEEE Transactions on Computational Intelligence and AI in Games 9, no. 4 (December 2017): 410–22. https://doi.org/10.1109/TCIAIG.2016.2623560.
- Summerville, Adam J, Morteza Behrooz, Michael Mateas, and Arnav Jhala. “The Learning of Zelda: Data-Driven Learning of Level Topology,” 2015, 5.
- Summerville, Adam, and Michael Mateas. “Super Mario as a String: Platformer Level Generation Via LSTMs.” ArXiv:1603.00930 [Cs], March 8, 2016. http://arxiv.org/abs/1603.00930.
- Summerville, Adam, Shweta Philip, and Michael Mateas. “MCMCTS PCG 4 SMB: Monte Carlo Tree Search to Guide Platformer Level Generation.” Proceedings of the AAAI Conference on Artificial Intelligence and Interactive Digital Entertainment 11, no. 3 (2015): 68–74.
- Valls-Vargas, Josep, Jichen Zhu, and Santiago Ontañón. “Graph Grammar-Based Controllable Generation of Puzzles for a Learning Game about Parallel Programming.” In Proceedings of the 12th International Conference on the Foundations of Digital Games, 1–10. FDG ’17. New York, NY, USA: Association for Computing Machinery, 2017. https://doi.org/10.1145/3102071.3102079.
- Viana, Breno M. F., and Selan R. dos Santos. “Procedural Dungeon Generation: A Survey.” Journal on Interactive Systems 12, no. 1 (August 13, 2021): 83–101. https://doi.org/10.5753/jis.2021.999.
- Volz, Vanessa, Jacob Schrum, Jialin Liu, Simon M. Lucas, Adam Smith, and Sebastian Risi. “Evolving Mario Levels in the Latent Space of a Deep Convolutional Generative Adversarial Network.” In Proceedings of the Genetic and Evolutionary Computation Conference, 221–28. GECCO ’18. New York, NY, USA: Association for Computing Machinery, 2018. https://doi.org/10.1145/3205455.3205517.

## Analyzing / Incorporating Semantic Meaning in Play

- Cook, Michael. “Procedural Generation and Information Games.” In 2020 IEEE Conference on Games (CoG), 253–60, 2020. https://doi.org/10.1109/CoG47356.2020.9231726.
- Gravina, Daniele, Antonios Liapis, and Georgios N. Yannakakis. “Constrained Surprise Search for Content Generation.” In 2016 IEEE Conference on Computational Intelligence and Games (CIG), 1–8. Santorini, Greece: IEEE, 2016. https://doi.org/10.1109/CIG.2016.7860408.
- Martens, Chris, Adam Summerville, Michael Mateas, Joseph Osborn, Sarah Harmon, Noah Wardrip-Fruin, and Arnav Jhala. “Proceduralist Readings, Procedurally.” Proceedings of the AAAI Conference on Artificial Intelligence and Interactive Digital Entertainment 12, no. 2 (2016): 53–59.
- Mateas, Michael, Peter Mawhorter, and Noah Wardrip-Fruin. “Intentionally Generating Choices in Interactive Narratives.” Accessed September 28, 2021. http://cs.uky.edu/~sgware/reading/citation.php?id=mateas2014intentionally.
- Mateas, Michael, and N. G. Wardrip-Fruin. “Defining Operational Logics,” June 28, 2021. https://escholarship.org/uc/item/3cv133pn.
- Mawhorter, Peter, Carmen Zegura, Alex Gray, Arnav Jhala, Michael Mateas, and Noah Wardrip-Fruin. “Choice Poetics by Example.” Arts 7, no. 3 (September 2018): 47. https://doi.org/10.3390/arts7030047.
- Osborn, Joseph C., Adam Summerville, and Michael Mateas. “Automated Game Design Learning.” In 2017 IEEE Conference on Computational Intelligence and Games (CIG), 240–47, 2017. https://doi.org/10.1109/CIG.2017.8080442.
- Osborn, Joseph C., Noah Wardrip-Fruin, and Michael Mateas. “Refining Operational Logics.” In Proceedings of the 12th International Conference on the Foundations of Digital Games, 1–10. FDG ’17. New York, NY, USA: Association for Computing Machinery, 2017. https://doi.org/10.1145/3102071.3102107.
- Osborn, Joseph Carter, Benjamin Samuel, and Michael Mateas. “Visualizing the Strategic Landscape of Arbitrary Games.” Information Visualization 17, no. 3 (July 1, 2018): 196–217. https://doi.org/10.1177/1473871617718377.
- Osborn, Joseph, Ben Samuel, Michael Mateas, and Noah Wardrip-Fruin. “Playspecs: Regular Expressions for Game Play Traces.” Proceedings of the AAAI Conference on Artificial Intelligence and Interactive Digital Entertainment 11, no. 1 (2015): 170–76.
- Riggins, Paul, and David McPherson. “Formal Game Grammar and Equivalence.” In 2020 IEEE Conference on Games (CoG), 206–13, 2020. https://doi.org/10.1109/CoG47356.2020.9231594.
- Ryan, James, Eric Kaltman, Andrew Fisher, Taylor Owen-Milner, Michael Mateas, and Noah Wardrip. GameSpace: An Explorable Visualization of the Videogame Medium, 2017. https://doi.org/10.13140/RG.2.2.33425.94565.
- Sacco, Owen, Antonios Liapis, and Georgios N. Yannakakis. “A Holistic Approach for Semantic-Based Game Generation.” In 2016 IEEE Conference on Computational Intelligence and Games (CIG), 1–8. Santorini, Greece: IEEE, 2016. https://doi.org/10.1109/CIG.2016.7860386.
- Summerville, Adam, Chris Martens, Sarah Harmon, Michael Mateas, Joseph Osborn, Noah Wardrip-Fruin, and Arnav Jhala. “From Mechanics to Meaning.” IEEE Transactions on Games 11, no. 1 (March 2019): 69–78. https://doi.org/10.1109/TCIAIG.2017.2765599.
- Summerville, Adam, Chris Martens, Ben Samuel, Joseph Osborn, Noah Wardrip-Fruin, and Michael Mateas. “Gemini: Bidirectional Generation and Analysis of Games via ASP.” Proceedings of the AAAI Conference on Artificial Intelligence and Interactive Digital Entertainment 14, no. 1 (September 25, 2018): 123–29.

## Generative Tools & Mixed Initiative Interaction

- Butler, Eric, Adam M. Smith, Yun-En Liu, and Zoran Popovic. “A Mixed-Initiative Tool for Designing Level Progressions in Games.” In Proceedings of the 26th Annual ACM Symposium on User Interface Software and Technology, 377–86. St. Andrews Scotland, United Kingdom: ACM, 2013. https://doi.org/10.1145/2501988.2502011.
- Colton, Simon. “Towards the Automatic Optimisation of Procedural Content Generators,” 2016. https://core.ac.uk/reader/83956140.
- Compton, Kate, and Michael Mateas. “Casual Creators: 6th International Conference on Computational Creativity, ICCC 2015.” Edited by Hannu Toivonen, Simon Colton, Michael Cook, and Dan Ventura. Proceedings of the 6th International Conference on Computational Creativity, ICCC 2015, Proceedings of the 6th International Conference on Computational Creativity, ICCC 2015, 2015, 228–35.
Davis, Nicholas Mark. “Human-Computer Co-Creativity: Blending Human and Computational Creativity,” January 2013, 4.
- Compton, Kate. “So You Want to Build a Generator...” Tumblr. Kate Compton (blog), February 22, 2016. https://galaxykate0.tumblr.com/post/139774965871/so-you-want-to-build-a-generator.
- Karth, Isaac, and Adam M. Smith. “Addressing the Fundamental Tension of PCGML with Discriminative Learning.” In Proceedings of the 14th International Conference on the Foundations of Digital Games, 1–9. San Luis Obispo California USA: ACM, 2019. https://doi.org/10.1145/3337722.3341845.
- Kreminski, Max, Melanie Dickinson, Michael Mateas, and Noah Wardrip-Fruin. “Why Are We Like This?: The AI Architecture of a Co-Creative Storytelling Game.” In International Conference on the Foundations of Digital Games, 1–4. FDG ’20. New York, NY, USA: Association for Computing Machinery, 2020. https://doi.org/10.1145/3402942.3402953.
- Liapis, Antonios. “Sentient Sketchbook : Computer-Assisted Game Level Authoring,” 2013, 8.
- Osborn, Joseph C., Melanie Dickinson, Barrett Anderson, Adam Summerville, Jill Denner, David Torres, Noah Wardrip-Fruin, and Michael Mateas. “Is Your Game Generator Working? Evaluating Gemini, an Intentional Generator.” Proceedings of the AAAI Conference on Artificial Intelligence and Interactive Digital Entertainment 15, no. 1 (October 8, 2019): 59–65.
- Powley, Edward J., Simon Colton, Swen Gaudl, Rob Saunders, and Mark J. Nelson. “Semi-Automated Level Design via Auto-Playtesting for Handheld Casual Game Creation.” In 2016 IEEE Conference on Computational Intelligence and Games (CIG), 1–8. Santorini, Greece: IEEE, 2016. https://doi.org/10.1109/CIG.2016.7860438.
- Samuel, Ben, Michael Mateas, and Noah Wardrip-Fruin. “The Design of Writing Buddy: A Mixed-Initiative Approach Towards Computational Story Collaboration.” In Interactive Storytelling, edited by Frank Nack and Andrew S. Gordon, 388–96. Lecture Notes in Computer Science. Cham: Springer International Publishing, 2016. https://doi.org/10.1007/978-3-319-48279-8_34.
- Smith, Gillian, Jim Whitehead, and Michael Mateas. “Tanagra: Reactive Planning and Constraint Solving for Mixed-Initiative Level Design.” IEEE Transactions on Computational Intelligence and AI in Games 3, no. 3 (September 2011): 201–15. https://doi.org/10.1109/TCIAIG.2011.2159716.
- Summerville, Adam James, and Michael Mateas. “Mystical Tutor: A Magic: The Gathering Design Assistant via Denoising Sequence-to-Sequence Learning.” In Twelfth Artificial Intelligence and Interactive Digital Entertainment Conference, 2016. https://www.aaai.org/ocs/index.php/AIIDE/AIIDE16/paper/view/13980.
