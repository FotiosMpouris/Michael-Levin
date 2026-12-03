---
title: "The Artificial Experimentalist"
created: 2026-12-03
updated: 2026-12-03
type: video
video_id: szSToXIc-wU
published: 2026-11-28
tags: [#video, #ai-architecture, #morphogenesis, #collective-intelligence]
sources: [raw/transcripts/2026-11-28-szSToXIc-wU.txt]
---

# The Artificial Experimentalist

- **Date published:** 2026-11-28
- **Speakers:** Marko Cvjetko (guest talk to the Levin lab), with questions from the audience (questioners are not named in the captions)
- **Format:** Guest talk and Q&A (56 min)
- **Watch:** https://www.youtube.com/watch?v=szSToXIc-wU
- **Topics:** [[ai-and-biology|AI and biology]], [[control-and-energy|Control, energy and information]], [[xenobots-and-anthrobots|Xenobots and anthrobots]]

## In one paragraph

Cvjetko, who introduces himself as a PhD student at a research centre in Bordeaux (the captions render it "INRA center"), presents a paper he says was accepted at this year's ALife conference, done "in collaboration with Benedict and Michael" (the captions give first names only). He says the idea came from studying the Levin lab's use of bioelectricity as an interface for steering cells. Instead of searching blindly for interesting patterns in a simulated world, he trains a reinforcement learning agent (software that learns by trial and reward) to nudge the world as it runs: first to build new self-sustaining patterns, then to steer them, and finally as a "high level interface" that lets a person guide a pattern through a maze with a few commands. The agent is charged for every action, so it learns to work with the system's own dynamics instead of overriding it. The Q&A covers how common interesting rules are, richer action types, whether the approach could work in a real petri dish or in gene expression space, and how few experiments the method needs.

## Main ideas (plain words)

- **The test world.** Cellular automata are grids of cells that update from their neighbours' states by a simple local rule; the Game of Life is the best-known one. Lenia is a continuous version, a whole space of such rules, with self-sustaining moving "creatures" such as the orbium. The hard part is that interesting behaviour hides in a small corner of a huge space of rules and starting states.
- **From open-loop search to closed-loop control.** Earlier methods (hand tuning, random search, novelty search, quality-diversity, goal-exploration algorithms) set up a run and watch what happens. He wants a controller that watches the grid and intervenes during the run. A motivating demo: adding small random noise to an orbium's state (not its rule) can make it explode, die, turn, or morph into a new stable pattern.
- **Design rules.** Interventions should be small, local and sparse, like "a short therapy, a pill" instead of daily treatment. The agent sees the last few grid states, gets a goal at the start of each episode, and can add or remove a small blob of mass at a chosen spot, or do nothing. The captions render the system's name as "Carl"; he says it stands for cellular automata and reinforcement learning.
- **Experiment 1, building patterns.** Reward: keep the grid's total mass at a sampled target, minus a cost for every action. To succeed cheaply, the agent has to create a pattern that then sustains itself. Trained with double deep Q-learning, it builds rotating and moving patterns that survive indefinitely after the agent is removed (checked by running 5,000 more steps). The costlier the actions, the less it acts. When the target mass is high it sometimes makes several small patterns.
- **Generalisation.** It copes with action sizes it was not trained on when the total change is similar, degrades gracefully when the rule's kernel is rescaled (trained at radius 10, tested 4 to 26), and can be used to map which Lenia rules hold self-sustaining patterns. Compared with an earlier mapping method that seeds polygons, each finds patterns the other misses; he says his needs only about 50 or 60 agent runs where the reference method used about 5,000 starting conditions.
- **Experiments 2 and 3, steering.** With an extra reward for moving toward a target direction, the agent turns patterns with a few targeted nudges; some patterns are "stubborn". Because the goal can be changed at any time, a human can steer a pattern through a maze with four or five high-level commands. Failure modes: the pattern grows and explodes, or dies out. He says Lenia's creator (the captions render the name "Bert Chen") was inspired by these experiments to make a Pac-Man game simulated within Lenia, in which the Pac-Man is the agent, steered by a human.
- **Open directions he lists.** The role of action costs outside robotics; smarter goal selection (automated curriculum learning); model-based methods, since the rule is known; stacking agents hierarchically; and real experiments, naming the lab's xenobot and bioelectricity work and its Mombot platform.
- **Q&A.** Asked what fraction of rule space is interesting, he says that for Lenia there are more rules that "give something rather than nothing", and that Lenia was built on rules already known to work, not found as a needle in a haystack. On real-world use he imagines a petri dish and a robot arm; one questioner says the same thinking applies in gene expression and other biological state spaces, and he agrees it could drive gene regulatory networks toward chosen attractors. A questioner who mentions working with Mombot asks about sample efficiency, since real experiments are expensive; he points to off-policy learning, curriculum methods and pretraining. Asked about interpretability, he says the agent's per-pixel action values show where it wants to act, but he has not yet studied them.

## Key quotes (word for word from YouTube's auto-generated captions)

> "we train reinforcement learning agents uh for for the purpose of uh discovery and control of self-organizing phenomena"  
https://www.youtube.com/watch?v=szSToXIc-wU&t=54s

> "we want the interventions to be uh small and local."  
https://www.youtube.com/watch?v=szSToXIc-wU&t=649s

> "just to maybe get a short therapy, a pill that makes you healthy as opposed to finding out that you need to have a therapy every day."  
https://www.youtube.com/watch?v=szSToXIc-wU&t=679s

> "kind of incentivize uh the reinforcement learning agent to kind of cooperate with this uh dynamical system rather than try to uh fight it"  
https://www.youtube.com/watch?v=szSToXIc-wU&t=872s

> "both of these patterns can uh survive indefinitely uh after the agent has been removed from the scene"  
https://www.youtube.com/watch?v=szSToXIc-wU&t=1034s

> "the agent acts less and less. The costlier are its actions."  
https://www.youtube.com/watch?v=szSToXIc-wU&t=1127s

> "can be used as sort of a high level interface uh that lets humans uh control complex systems."  
https://www.youtube.com/watch?v=szSToXIc-wU&t=1739s

> "there is more linear update rules that give something rather than nothing."  
https://www.youtube.com/watch?v=szSToXIc-wU&t=2366s

> "we should be thinking about this stuff in gene expression space and biological state space and so on."  
https://www.youtube.com/watch?v=szSToXIc-wU&t=2582s

> "we have to think very hard about uh like every single sample and intervention we carry out because it's expensive to run experiments in the real world"  
https://www.youtube.com/watch?v=szSToXIc-wU&t=2965s

> "we just apply the reinforcement learning agent 50 or 60 times."  
https://www.youtube.com/watch?v=szSToXIc-wU&t=3113s


> Source: YouTube auto-generated captions, speakers not labeled; wording is provisional ("linear" in the eighth quote is the captions' rendering of Lenia). Timestamps point to the start of the stretch that holds the quote, give or take a few seconds. Quotes 1 to 8 and 11 are Cvjetko; quotes 9 and 10 are audience questioners the captions do not name.
