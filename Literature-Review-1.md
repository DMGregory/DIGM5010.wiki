# Topic Area / Keywords:

- **Procedural Content Generation (PCG) for Games**


- **Mixed Initiative Interaction**

  A paradigm of **human-computer interaction** and AI in which human users and computer algorithms **collaborate** to produce an output. Rather than humans initiating every action, the system can also take initiative, such as proposing options for the human users to choose between, or "replying" by completing or continuing the work initiated by the user. This sits between full manual creation where a human must author every aspect of the output, and full generativity where an AI produces a complete work without supervision/intervention - here the AI can act like a **peer or assistant**, **amplifying** what human users can accomplish alone.

- **Wave Function Collapse (WFC)**

  An **AI constraint-solving algorithm** [originally introduced by Maxim Gumin in 2016](https://twitter.com/ExUtumno/status/781833475884277760), and inspired by analogy with quantum mechanics. Unsolved parts of the problem - commonly blank areas of the image in texture synthesis or empty regions of a video game level to be designed - are considered to be in a "superposition" of all possible states with associated probability weights. Those with the least uncertainty are pseudo-randomly "collapsed" down to one of the remaining possibilities, and the consequences of that choice are propagated through the probabilities of the remaining unsolved parts.

# Problem Statement:

Wave function collapse has generated interest in game PCG circles for its **flexibility**, and its **intuitive operation**. In contrast to many procedural techniques, watching WFC propagate recalls the way a human might solve a problem - working gradually from the parts they know and extending further in as they gain confidence about what would fit next.

It can be "art directed" by feeding it **examples**, and it can generate similar outputs from scratch, or be used in a **mixed initiative** context where it suggests completions or adaptations of a work to fit with localized changes made by the user. The algorithm's **graph-based** structure opens the possibility that it can find uses outside the regular grids of pixels or square/cubic tiles in which it's been conventionally applied. 

But as a local constraint-solving algorithm, it **struggles to incorporate large-scale features**, such as ensuring that a generated level is connected and navigable, or including semantically meaningful points of interest or landmarks, or supporting satisfying arcs of gameplay. This has somewhat limited its adoption to generating small, controlled, relatively uniform outputs like the islands in [Bad North](https://en.wikipedia.org/wiki/Bad_North) or houses of [Townscaper](https://en.wikipedia.org/wiki/Townscaper), or to minor variances in layout and detail as seen in portions of [Caves of Qud](https://en.wikipedia.org/wiki/Caves_of_Qud) maps.

**It's still unclear how game designers and level designers can best work with this technology to support game content creation.**

I want to research ways this algorithm has been applied, modified, and hybridized with other techniques, and **design a novel workflow** incorporating WFC where the AI can help solve **larger scale** or more **semantically-meaningful** parts of the game level creation problem.

# Initial Reading List:

## Wave Function Collapse:

