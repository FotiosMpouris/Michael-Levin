---
title: "On Growth, Form, & Function: Reusable Regulatory Handles Control Phenotypic Variation"
created: 2026-12-17
updated: 2026-12-17
type: video
video_id: kH-pGld8rH4
published: 2026-12-13
tags: [#video, #morphogenesis, #ai-and-biology, #regeneration]
sources: [raw/transcripts/2026-12-13-kH-pGld8rH4.txt]
---

# On Growth, Form, & Function: Reusable Regulatory Handles Control Phenotypic Variation

- **Date published:** 2026-12-13
- **Speakers:** Ben Hartl, with questions from attendees and a comment from Michael Levin (the captions do not label speakers)
- **Format:** Symposium talk and Q&A, day 2 of the lab's John Templeton Foundation wrap-up workshop on biological goals (33 min)
- **Watch:** https://www.youtube.com/watch?v=kH-pGld8rH4
- **Series:** day 2 of the symposium (the computational talks, Levin wrote on X) also includes [[2026-12-13-prisoners-dilemma-multicellularity-lakshwin-shreesha|Extending Iterated, Spatialized Prisoners' Dilemma and Multicellularity]], [[2026-12-13-fundamental-symmetries-chris-fields|How much can we get from fundamental symmetries]], [[2026-12-13-odds-and-ends-robert-chis-ciure|Odds and ends]], [[2026-12-13-functional-agency-ratchet-federico-pigozzi|The Functional Agency Ratchet]], [[2026-12-13-do-llms-pursue-goals-hananel-hazan|Do LLMs Pursue Goals?]] and [[2026-12-13-group-discussion-2-biological-goals|Group Discussion #2]]. Day 1 starts with [[2026-12-05-introduction-symposium-biological-goals|the symposium introduction]].
- **Topics:** [[ai-and-biology|AI and biology]], [[regeneration|Regeneration]], [[cognition-in-cells|Cognition in cells]]

## In one paragraph

In 1917 D'Arcy Thompson showed that the shapes of related species can often be turned into each other by stretching a simple grid, as with a porcupine fish and a sunfish. Hartl asks where, inside a growing body full of problem-solving cells, those transformations could come from. His model is the neural cellular automaton (NCA): a grid of cells, each running the same small neural network as its "regulatory network", trained to grow a target picture. By adding a small learned tweak to that network, scaled by a single number, he can make the same cells grow the fish wider, taller, bigger or smaller, including at scales it was never trained on, and the same tweak works zero-shot on other trained shapes. Blending the tweaks for eight fish species gives smooth, healthy-looking in-between forms, where a plain image autoencoder only overlays two pictures. Across about 20,000 emoji shapes, the learned tweaks cluster by style and contain directions for scaling and segmenting. Everything is in silico so far; the long-term goal is an "anatomical compiler" that turns a drawn shape into rule changes.

## Main ideas (plain words)

- **Thompson's puzzle.** Simple mathematical transformations relate the forms of different species, but nobody knows which developmental "levers" produce them.
- **Bodies are problem solvers.** Regenerating limbs, "Picasso" tadpoles whose scrambled faces fix themselves, and an eye grown on a tadpole's tail that the animal could see with all show that cells work toward outcomes, not a fixed script.
- **Genome as compressed code.** Evolution squeezes the plan for a body through a single cell, like the bottleneck of an autoencoder; development then rebuilds the body. He prefers to think of cells reading the genome "as a kind of prompt" and adjusting to context, because biology is recurrent, not one-pass.
- **The NCA model.** Each cell sees only its neighbors and runs a small neural network; trained together, the cells grow a chosen shape.
- **Control handles.** A small change to the network's weights, scaled by a single number in x and in y, rescales the grown fish and generalizes to unseen scales. The tweak touches roughly 2% of the parameters, and it transfers zero-shot to NCAs trained on other shapes (one shown is a red fire extinguisher).
- **Better than an autoencoder.** Interpolating in an image autoencoder's latent space fails between species (it overfits and overlays). Mixing the species tweaks on the growth rules instead gives smooth, healthy-looking hybrids.
- **Searching for handles.** In the weights trained on about 20,000 emojis, directions emerge for scaling, style and splitting into segments.
- **Next steps.** Predict what will grow from the network alone, move to real gene-regulatory or physiological networks, and aim for inverse design. In the Q&A he says the planarian's messy genome suggests the "agency" sits in the cell collective, not only the genome; Levin notes that both have papers on planaria, and adds that the math, not only physics, gives "something for free".

## Key quotes (word for word from YouTube's auto-generated captions)

> "the shapes of different specimen um they they are often related by simple mathematical transformations."  
https://www.youtube.com/watch?v=kH-pGld8rH4&t=43s

> "evolution acts as the encoder."  
https://www.youtube.com/watch?v=kH-pGld8rH4&t=574s

> "they are far better off in interpreting that genome as a kind of prompt."  
https://www.youtube.com/watch?v=kH-pGld8rH4&t=632s

> "biology is intrinsically recurrent."  
https://www.youtube.com/watch?v=kH-pGld8rH4&t=663s

> "simply by by tweaking two numbers"  
https://www.youtube.com/watch?v=kH-pGld8rH4&t=898s

> "only capture roughly 2% of all the parameters."  
https://www.youtube.com/watch?v=kH-pGld8rH4&t=972s

> "We simply applied it zero shot"  
https://www.youtube.com/watch?v=kH-pGld8rH4&t=1006s

> "all of them formed phenotypes that are that that look healthy I would say."  
https://www.youtube.com/watch?v=kH-pGld8rH4&t=1264s

> "all of this is um is in silico at the moment"  
https://www.youtube.com/watch?v=kH-pGld8rH4&t=1520s

> "imagine a system where you draw a particular phenotype, you then can then put this through an anatomical compiler"  
https://www.youtube.com/watch?v=kH-pGld8rH4&t=1533s

> "the physics gives you something for free, but the math too, right?" (Levin, from context)  
https://www.youtube.com/watch?v=kH-pGld8rH4&t=1997s

> Source: YouTube auto-generated captions, speakers not labeled; wording is provisional ("Darcy Thompson" is D'Arcy Thompson). Timestamps point to the start of the stretch that holds the quote, give or take a few seconds. Quotes are Hartl unless marked. All results are computer models; the talk does not name a paper for them.
