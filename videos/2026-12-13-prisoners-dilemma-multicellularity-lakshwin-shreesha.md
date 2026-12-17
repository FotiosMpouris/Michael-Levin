---
title: "Extending Iterated, Spatialized Prisoners' Dilemma and Multicellularity"
created: 2026-12-17
updated: 2026-12-17
type: video
video_id: FKL0v7CnmzA
published: 2026-12-13
tags: [#video, #collective-intelligence, #basal-cognition, #ai-and-biology]
sources: [raw/transcripts/2026-12-13-FKL0v7CnmzA.txt]
---

# Extending Iterated, Spatialized Prisoners' Dilemma and Multicellularity

- **Date published:** 2026-12-13
- **Speakers:** Lakshwin Shreesha, with questions from attendees and comments from Michael Levin (the captions do not label speakers; Levin's lines are identified from context)
- **Format:** Symposium talk and Q&A, day 2 of the lab's John Templeton Foundation wrap-up workshop on biological goals (33 min)
- **Watch:** https://www.youtube.com/watch?v=FKL0v7CnmzA
- **Series:** day 2 of the symposium (the computational talks, Levin wrote on X) also includes [[2026-12-13-reusable-regulatory-handles-ben-hartl|On Growth, Form, & Function]], [[2026-12-13-fundamental-symmetries-chris-fields|How much can we get from fundamental symmetries]], [[2026-12-13-odds-and-ends-robert-chis-ciure|Odds and ends]], [[2026-12-13-functional-agency-ratchet-federico-pigozzi|The Functional Agency Ratchet]], [[2026-12-13-do-llms-pursue-goals-hananel-hazan|Do LLMs Pursue Goals?]] and [[2026-12-13-group-discussion-2-biological-goals|Group Discussion #2]]. Day 1 starts with [[2026-12-05-introduction-symposium-biological-goals|the symposium introduction]].
- **Topics:** [[cognition-in-cells|Cognition in cells]], [[ai-and-biology|AI and biology]], [[platonic-space-and-ingressing-minds|Platonic space and ingressing minds]]

## In one paragraph

Game theory explains how agents compete and cooperate, but not why they so often fuse into a bigger whole. Shreesha adds two moves to the classic prisoner's dilemma played on a grid: "merge" (two neighbors become one agent) and "split" (a merged agent breaks back into its parts). Merging earns no points, yet agents with longer memories merge aggressively until the whole grid is one agent, because merging carries the better strategy forward and works like evolution. Merged, "multicellular" agents beat single ones, large agents act in ways their parts can't explain, and coloring the same run by behavior instead of by body shows different "agents", which leads him to define an agent as something an observer measures. He says the work is published, with code and an online demo. In the Q&A Levin points out that here, as when you cut a slime mold, an agent's own moves change how many players are in the game, and that the reward collapses at the end when one giant agent has no one left to play with.

## Main ideas (plain words)

- **The setup.** Agents sit on a grid and play repeated prisoner's dilemma games with random neighbors. Each has a learnable, probabilistic strategy that depends on a memory of past moves, so memory size sets how sophisticated a strategy can be.
- **Merge and split.** Two new moves: merging fuses two agents into one that takes over both spaces, and splitting undoes it. Merging pays nothing on the score table.
- **Why merge anyway?** With memory of two or more moves, agents race to merge into one grid-wide agent. Merged groups score better than single agents, because a merge keeps the better strategy of the two, so it acts like natural selection.
- **A paradox about memory.** In mixed populations, high-memory agents usually win, but they win about as often as agents with no memory that move at random. Shreesha's explanation: merges shrink the number of opponents, so learning strategies never get enough feedback, and "evolution" beats learning.
- **Structure, not noise.** Large agents tend to be surrounded by small ones, and by a mutual-information measure, larger agents together with their surroundings carry information their parts don't.
- **What is an agent?** Colored by body boundaries and colored by behavior, the same simulation shows different agents. His answer: an agent needs an observer and something measurable, so agents could be looked for in behavior, gene-expression, body-shape or even "platonic" spaces.
- **Rewards matter.** Asked whether a reward for splitting would change things, he says yes: reward splitting and agents split.
- **Levin's additions (from context).** The payoff table alone doesn't decide what wins, as in classic prisoner's dilemma results. He describes a slime-mold (Physarum) experiment from a preprint the lab never published: cut a piece off, and the piece can choose to eat the food alone or rejoin, a choice that didn't exist before the cut. And when everything has merged, the reward plummets because there is no one left to play with; he sketches three futures: heat death, a cycle of fusing and fragmenting, or a merged agent reaching a new problem space.

## Key quotes (word for word from YouTube's auto-generated captions)

> "this tendency for agents to merge doesn't have a theoretical or a computational framework."  
https://www.youtube.com/watch?v=FKL0v7CnmzA&t=52s

> "merge can be thought of as an evolutionary operator."  
https://www.youtube.com/watch?v=FKL0v7CnmzA&t=187s

> "multicellular groups do consistently beat unicellular tissues."  
https://www.youtube.com/watch?v=FKL0v7CnmzA&t=450s

> "high memory agents win as often as no memory agents"  
https://www.youtube.com/watch?v=FKL0v7CnmzA&t=577s

> "an agent has to do with an observer without an observer you cannot have an agent"  
https://www.youtube.com/watch?v=FKL0v7CnmzA&t=902s

> "collective organization spontaneously emerges through interactivity."  
https://www.youtube.com/watch?v=FKL0v7CnmzA&t=1000s

> "we had a preprint that we never actually published" (Levin, from context)  
https://www.youtube.com/watch?v=FKL0v7CnmzA&t=1508s

> "there are behaviors that change the number of players." (Levin, from context)  
https://www.youtube.com/watch?v=FKL0v7CnmzA&t=1549s

> "evolution outperforming learning."  
https://www.youtube.com/watch?v=FKL0v7CnmzA&t=1620s

> "when you merge into one giant mass, you have no no one else to play with." (Levin, from context)  
https://www.youtube.com/watch?v=FKL0v7CnmzA&t=1810s

> Source: YouTube auto-generated captions, speakers not labeled; wording is provisional. Timestamps point to the start of the stretch that holds the quote, give or take a few seconds. Quotes are Shreesha unless marked. He says the work is published and names Levin, Federico and Adam as co-authors; the talk does not give the paper's title. The Physarum result is, in Levin's words, from a preprint the lab never published.
