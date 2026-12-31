# Wiki Log — Michael Levin

## 2026-06-15

**Ingest:** "Mind May Be Older Than the Brain" — Philosophy Everyday, LCqJKGnRcbA

**Created entities:**
- michael-levin (researcher profile, current work at Tufts)
- xenobots-anthrobots (synthetic organisms, demonstrated learning/self-replication)

**Created concepts:**
- cognitive-lightcone (goal-scale framework for intelligence scaling)
- bioelectric-pattern-language (how voltage encodes morphogenetic info)
- basal-cognition (continuum theory of mind across all scales)
- morphogenetic-field (pattern space where organism form is specified)
- platonic-space (speculative framework for Levin's ideas on abstract patterns)

**Created queries:**
- 2026-06-15-morphogenetic-templates (CRITICAL: where are templates stored?)
- 2026-06-15-xenobot-cognition (what cognitive capacities do xenobots have?)
- 2026-06-15-embodiment-potential (why does embodiment unlock behavioral potential?)

**Key findings:**

1. **Template Problem (CRITICAL):** Levin emphasizes this repeatedly — if regenerating tissues "know" the correct morphology, where is that information stored? DNA is necessary but insufficient. Bioelectric patterns are the leading hypothesis, but the mechanism is still unknown. This is the keystone question.

2. **Bioelectricity as Computational Substrate:** Not just biophysics "noise" — actual information encoding. Voltage gradients are how cells represent morphogenetic goals and coordinate at scale. Testable: manipulate bioelectricity → change morphology, DNA unchanged.

3. **Cognitive Glue Mechanisms:** Gap junctions create "mind meld" effects where cells can't distinguish their own memories from collective memories. This expands cognitive lightcone by enabling spatial/temporal integration.

4. **Xenobots as Proof of Concept:** Same frog cells in novel configuration → novel morphology. Demonstrates: form is not hard-coded in DNA; cells can self-organize around bioelectric patterns. Learning demonstrated; other cognitive abilities still being tested.

5. **Platonic Space Hypothesis:** Most speculative but most ambitious. Claims biological systems access abstract mathematical patterns with causal power. Explains "unexpected" behaviors that can't be attributed to design, evolution, or learning alone.

6. **Continuous Spectrum of Mind:** Rejects binary "minded/non-minded" categories. Intelligence is about goal-scale, not substrate or presence of neurons. Single cells have basal cognition pursuing homeostatic goals.

**Connections to note:**
- Bioelectricity ↔ Morphogenesis ↔ Regeneration ↔ Development (unified by pattern-space framework)
- Cognitive Glue ↔ Neural Integration ↔ Collective Intelligence (scaling laws)
- Basal Cognition ↔ Embodied Cognition ↔ Relational Ontology (philosophy of mind shift)
- Platonic Space ↔ Emergent Behavior ↔ AI Capability (theoretical implications)

**Next priorities:**
- Empirical resolution of template problem (likely 2-5 years)
- Xenobot cognitive tests (ongoing, results in 1-3 years)
- Bioelectric mechanism clarification (medium-term)
- Embodied AI experiments (could inform both biology and AI)

**Confidence levels:**
- Bioelectric effects: HIGH (demonstrated in multiple labs)
- Cognitive lightcone framework: MEDIUM (theoretical, useful, not yet universally adopted)
- Basal cognition: MEDIUM-HIGH (philosophically interesting, empirically supported but challenged)
- Platonic space: LOW (speculative, needs formalization and testing)
- Xenobot cognition: MEDIUM (learning demonstrated, full profile unknown)

**Maturity assessment:**
- Bioelectric pattern control: DEMONSTRATED (lab-proven)
- Morphogenetic field model: THEORETICAL (well-supported but incompletely understood)
- Regenerative medicine applications: NEAR-TERM (animal trials ongoing, hoping for FDA soon)
- Xenobot/anthropot applications: SPECULATIVE (cognitive status unclear, ethical framework needed)

---

## Ingest Statistics

| Category | Count | Status |
|----------|-------|--------|
| Entities | 2 | new |
| Concepts | 5 | new |
| Queries | 3 | new |
| Pages | 10 | new |

**Transcript analysis:** 2303 lines, ~82 minutes of content. Key sections: 
- Intro/overview (0-5 min)
- Mind continuum argument (5-12 min)
- Cognitive lightcone definition (13-16 min)
- Bioelectric glue mechanisms (16-20 min)
- Xenobots/anthrobots demonstration (21-35 min)
- Platonic space hypothesis (42-54 min)
- Embodied algorithms (59-64 min)
- Regenerative medicine applications (77-82 min)

## 2026-10-15 — channel ingest + companies tracker
- Pulled YouTube auto-captions (yt-dlp, en-orig) for the 10 most recent videos on @drmichaellevin; transcripts in raw/transcripts/.
- Added videos/ (10 pages), topics/ (8 hub pages), whats-new.md, vision.md, companies/companies-tracker.md.
- All quotes verified as exact substrings of the caption transcripts. Company links checked 2026-10-15.
- Public site built from this repo with site/build.py and published on here.now.

## [2026-10-16] update | Michael Levin profile page rebuilt
- entities/michael-levin.md rewritten from lab site, 7 peer-reviewed papers (DOIs checked on Crossref), blog, X; evidence labels (Confirmed / His words / Our reading). Typos fixed, broken [[xenobots]] link fixed.
- Nav link added; site/check.py deterministic checks added. Republished (anonymous, 24h) at https://inner-breeze-5fr8.here.now/ because the 10/15 publish expired and the saved here.now API key was rejected.

## [2026-10-16] redesign | Morphospace public site
- New home: "Latest from Levin" feed (feed/latest.json, 39 dated items from YouTube, Crossref, X, thoughtforms.life), then topics, papers, companies, profile. New identity, self-hosted fonts (OFL).
- Personal material removed from public pages; vision.md moved to the private notes. check.py now blocks any personal name, future-dated items and dead feed links.
- feed/refresh.py + feed/UPDATE.md for the Thursday routine.

## [2026-10-22] weekly refresh
- Feed: 2 videos (SiTlGdMKQNo Jian Shu guest talk, YxmSCElKdm0 "New Bodies, Unconventional Minds", both 2026-10-17), 1 preprint (Clofilium in colorectal cancer, 2026-10-19), 2 X posts (cell trainer platform 2026-10-21, Venn poll 2026-10-22). whats-new.md updated.
- YouTube blocked yt-dlp (bot check / 429), so no captions and no video pages this week; refresh.py now falls back to the channel RSS for dates and titles. check.py: ERRORS 0. Published to inner-breeze-5fr8 (version 01M5HWVWW27QBPQ2BNT9B5DMMR).

## [2026-10-29] weekly refresh
- Feed: 4 videos (Lior Nissim 10/29, Benjamin De Bari-Cheung 10/28, Debanik Bhattacharjee 10/26, Chris Fields 10/25), 1 preprint (Xenopus limb/brain transcription, 10/24), 1 peer-reviewed paper (nanofluidic reservoir computing, 10/23), 5 X posts (10/23 to 10/26). whats-new.md, index.md and topic hubs updated.
- Captions pulled with the vaulted-cookie yt-dlp method for all 8 videos missing pages (4 new plus SiTlGdMKQNo, YxmSCElKdm0, P803O6opd3o, YXXYM3Z4fV0); 8 video pages written, every quote checked word for word against the captions. Transcripts in raw/transcripts/. Companies tracker unchanged (YxmSCElKdm0 repeats the "four companies" licensing disclosure already noted).
- check.py --links: ERRORS 0. Published to inner-breeze-5fr8 (version 01M63XT3Z373ND3H6J8FBRTZGS). The box lacks the `file` utility (apt mirror returned 500), so publish.sh ran with a fallback shim returning application/octet-stream for unknown extensions only.

## [2026-11-05] weekly refresh
- Feed: 3 videos (Narcis Marincat "Is consciousness popularity?" 11/5, "Thoughts as Thinkers ... within & without us" 10/31, Conversation #1 with Martin Šolc 10/30), 2 preprints (topoietic model of collective morphogenesis, 11/4; enteroendocrine L-cells, 11/4), 1 blog post (Interactive MindMap, 11/4), 3 X posts (11/1 to 11/4). Fixed HTML italics in the topoietic preprint title from Crossref. Skipped one 11/5 X post that is media-only with no words to quote.
- Captions pulled with the vaulted-cookie yt-dlp method for all 3 videos; 3 video pages written, every quote checked word for word against the captions. Transcripts in raw/transcripts/. whats-new.md, index.md and topic hubs updated. Companies tracker: added the 10/31 "three or four companies" licensing disclosure.
- check.py --links: ERRORS 0. Published to inner-breeze-5fr8 (version 01M6P1SH3SK4AQE8VTGGJ6KJG2), authenticated, first try, using the same /tmp/fileshim fallback for the missing `file` utility.

## [2026-11-12] weekly refresh
- Feed: 2 videos (Glanzman "Evidence for intracellular memory storage and its implications for AI" 11/11, Siegelmann "Super Turing Computing" 11/6), 1 X post ("A beautiful animal" 11/12). No new Crossref papers or blog posts. Skipped X posts that are only a link or nature photography (11/5 and 11/6 link-only posts, 11/10 and 11/11 #naturephotography).
- Captions pulled with the vaulted-cookie yt-dlp method for both videos; 2 video pages written, quotes checked word for word against the captions. Transcripts in raw/transcripts/. whats-new.md, index.md and topic hubs updated. Companies tracker: no change.
- check.py --links: ERRORS 0 (one transient error on first run, clean on rerun). Published to inner-breeze-5fr8 (version 01M782YMWKB7WTGD8D42VJEE51), authenticated, first try, using the /tmp/fileshim fallback for the missing `file` utility.

## [2026-11-19] weekly refresh
- Feed: no new items. YouTube channel newest is still the 11/11 Glanzman talk; no new Crossref papers (ORCID) since 11/4; no new thoughtforms.life posts since 11/4. X: only #naturephotography posts since 11/12 (11/14, 11/16), skipped. No videos missing pages. Only feed checked_at updated.
- check.py --links: ERRORS 0. Published to GitHub Pages (gh-pages da5b918, CNAME and .nojekyll kept).

## [2026-11-22] guest interviews and talks on other channels
- Added summary pages for 6 appearances by Levin on other people's YouTube channels: Wandering Thoughts roundtable with Karl Friston and Robert Chis-Ciure (2026-11-18), ERA MiniCon career talk (uploaded 2026-11-12, recorded 2026-08-16), Science Conversations (2026-10-28), Human Potential Lab with Scott Barry Kaufman (2026-10-28), Arjun Khemani (2026-09-21), Bernardo Kastrup (2026-09-09). Upload dates from yt-dlp.
- Captions pulled with the vaulted-cookie yt-dlp method. All transcripts read in full; every quote checked word for word against the captions with a script and linked to its timestamp. Transcripts in raw/transcripts/.
- Spelling: "Mambot" changed to "Mombot" in 5 existing pages to match the lab's own blog (thoughtforms.life).
- New entity pages: karl-friston, robert-chis-ciure. Feed: 7 guest items added to feed/latest.json (appearance: guest), including the existing 2026-10-20 632nm page. index.md, whats-new.md, topic hubs (list lines now use a colon instead of a dash), the Levin profile and the companies tracker (his Morphoceuticals simulator remark, 2026-09-21) updated.
- YouTube search sweep (2026-09-01 to 2026-11-22) for interviews, podcasts, conversations and talks: skipped "This May Be The Most Important Video You'll Watch This Year" (A Curious Birb, 2026-09-02; a documentary about Levin, not an appearance), "No.1 Biopsychist: Michael Levin's Platonic Minds" (Giant's Shoulder, 2026-09-28; John Vervaeke interview that only mentions Levin) and a Fox News clip about Mark Levin (name match only).


## [2026-11-22] guest appearances: second search pass
- A second YouTube search filtered to the last month (uploads since about 2026-10-22) found two more guest appearances, now with pages: "CCS26 Satellite keynote: Michael Levin, Thoughts as Thinkers" (Complex Systems and Contemplative Studies, published 2026-10-28, recorded 2026-10-15) and "At the Edge of Our World Model" (State of the World Forum 2026, Day 2, published 2026-11-12, recorded 2026-11-07; the page covers only Levin's panel inside the 3.5-hour stream). Transcripts read in full (for the forum, Levin's whole session); quotes checked word for word against the captions.
- Skipped from this pass: a Ukrainian-language reupload of the Science Conversations interview (Vibecoding Haven), a 13-minute reupload of the 632nm interview (GORVS S), short clips under 10 minutes, and commentary or explainer videos about Levin's work by others (Starfade, Anders, Adam's Fall, Rook Prime, Sip&Talk). Not confirmed either way and left out for now: a 14-minute "Living Cells Build Self-Replicating Robots? | Michael Levin" (Cortex Play Global; metadata blocked) and an 18-minute Hebrew-titled "part 1" video (Yosi Vinbaiter); both look like excerpts.

## [2026-11-26] weekly refresh
- Feed: 3 videos, all guest talks on the lab channel: Patricia Craja "Percepia" (11/26), Richard Novak "Solving Rare at Scale" (11/25, on Unravel), Andrea Roli "Shaping dynamics through the environment" (11/24). 3 X posts: Unravel/Novak talk (11/25), "Galls!" (11/22), Morphoceuticals teaser (11/22). Skipped #NaturePhotography posts (11/14, 11/16, 11/25). No new Crossref papers.
- Blog: added "Galls" (thoughtforms.life/galls/) with its real published date, 2023-10-06 (WordPress post 292; modified 2026-11-22, the day he linked it on X). refresh.py did not miss a new post: the RSS feed lists posts by original publish date, and this is a 2023 post that was updated, not a new one. No code change needed.
- Captions pulled with the vaulted-cookie yt-dlp method for all 3 videos (en-orig, first try); transcripts in raw/transcripts/, read in full. 3 video pages written; every quote checked word for word against the captions with a script, with &t= timestamps. Speakers labeled from title and captions only. Levin's mention of a preprint on regulatory networks playing video games is labeled as a preprint; the Pigozzi forgetting/ratchet work is noted as not yet out; Unravel's clinical figures are labeled as the company's own.
- index.md, whats-new.md, topic hubs (ai-and-biology, mind-body, xenobots-and-anthrobots, platonic-space, cognition-in-cells, control-and-energy) and the companies tracker (new "Recent" notes on Morphoceuticals and Unravel from Levin's posts and Novak's talk) updated.
- check.py --links: ERRORS 0 (warnings only: 403/406 from publisher and lab sites, unresolved wikilinks in SCHEMA.md and log.md). Published to GitHub Pages: gh-pages 6205e95 (CNAME and .nojekyll kept). Wiki source on main: facc519.

## [2026-12-03] weekly refresh
- Feed: 2 videos, both guest talks on the lab channel: Memo Akten and Katie Hofstadter "Cosmosapience" (12/3), Marko Cvjetko "The Artificial Experimentalist" (11/28). 4 X posts: Cancer and Cellular Voltage blog link (11/29, link only, added as asked), "If you're wondering where to start with our work:" (11/28), CCS 2026 keynote playlist with @HirokiSayama (11/27; the t.co link resolves to youtube.com/playlist?list=PLUx7aVEGoz7g, which is the full id, confirmed by the X API expanded_url and yt-dlp), Endnote library and bioelectromagnetics bibliography (11/27). Skipped the 11/26 nature-photography post (macrophotography-i). No new Crossref papers.
- Blog: added 3 thoughtforms.life posts he linked on X, with real published dates from the WordPress REST API: Starter Pack (2023-11-16, post 785, modified 2024-06-15), Cancer and Cellular Voltage (2023-11-14, post 1808), My Reference lists (2023-10-29, post 1547). refresh.py did not miss new posts: all three are 2023 posts, none modified recently. No code change needed.
- Captions: Cvjetko pulled with the vaulted-cookie yt-dlp method (en-orig, first try). "Cosmosapience" was uploaded at 6:10 AM ET the same day and YouTube had no captions or auto-captions yet (checked three times with the same method); its transcript is a Whisper small.en transcription of the audio, and every quote was also checked against Whisper medium.en (quotes where the two models disagreed were dropped). Both transcripts in raw/transcripts/, read in full; quotes checked word for word with a script, with &t= timestamps. Speakers labeled from title and transcript only (Levin as the host addressed as "Mike"). Levin's language-model "microbiome" project is labeled not peer reviewed, as he says; the coupled-ODE "ratchet" finding is noted as having no paper named.
- index.md, whats-new.md and topic hubs (ai-and-biology, control-and-energy, xenobots-and-anthrobots, platonic-space-and-ingressing-minds, mind-body) updated. Companies tracker: no change.
- check.py --links: ERRORS 0 (warnings only: 403/406 from publisher and lab sites, unresolved wikilinks in SCHEMA.md and log.md). Published to GitHub Pages: gh-pages 99fd61f (CNAME and .nojekyll kept); live site confirmed serving the new build. Wiki source on main: 0819305.

## [2026-12-10] weekly refresh
- Feed: 8 videos on the lab channel. Seven are day 1 of the John Templeton Foundation wrap-up symposium (playlist "JTF Project Workshop 2026", confirmed with yt-dlp): Levin's introduction, Léo Pio Lopez "Misalignment in aging", Stefania Kapsetaki "Transcriptional solutions of planaria", Haleh Fotowat "Neurobots", Vaibhav Pai "Movement Ecology of Xenobots", Levin "New Living Beings as Mirrors and Periscopes", Group Discussion #1 (all 12/5). One guest talk: Mena F. Abdelsayed "The Heart's Signal and the Brain that Reads It" (12/8). One more playlist entry (0rXZY38u1mw) is private and was not added. 1 new Crossref paper: Pezzulo and Levin, "Bootstrapping Life-Inspired Machine Intelligence", Physics of Life Reviews (DOI registered 12/8, peer reviewed). 4 X posts: Book suggestions blog link (12/9, link only), But Where is the Memory?! blog link (12/8, link only), old DEC floppies post (12/5, 9:00 PM ET; full note_tweet text), "flat out with deadlines" + symposium playlist (12/5). No #NaturePhotography posts in the window.
- Blog: added 2 thoughtforms.life posts he linked on X, with real published dates from the WordPress REST API: Book suggestions (2023-12-13, post 2306, modified 2023-12-28) and But Where is the Memory?! (2023-10-31, post 1565). Both are 2023 posts; refresh.py did not miss anything new. No code change needed.
- Captions: pulled with the vaulted-cookie yt-dlp method for all 8 videos (en-orig). First pass: 4 of 8 got "Sign in to confirm you're not a bot"; the same method retried a minute later with 25 s spacing got all 4. Transcripts in raw/transcripts/ (HTML entities unescaped), read in full. 8 video pages written; every quote checked word for word against the captions with a script, with &t= timestamps. Speakers labeled from titles and captions; Levin's lines in Q&A attributed from context and marked so. Kapsetaki's study labeled as a bioRxiv preprint; Levin's counterfactual-ecology result labeled not peer reviewed in his words; Abdelsayed's human studies labeled proposed, not running.
- index.md, whats-new.md and topic hubs (ai-and-biology, bioelectricity, cognition-in-cells, mind-body, platonic-space-and-ingressing-minds, regeneration, xenobots-and-anthrobots) updated. Companies tracker: no change.
- check.py --links: ERRORS 0 (warnings only: 403/406 from publisher and lab sites, unresolved wikilinks in SCHEMA.md and log.md). Published to GitHub Pages: gh-pages 16fcc0b (CNAME and .nojekyll kept); live site confirmed serving the new build. Wiki source on main: 9d5e78c.

## [2026-12-17] weekly refresh
- Feed: 7 videos on the lab channel, all day 2 of the John Templeton Foundation goals symposium (all 2026-12-13; playlist now titled "JTF Goals Project Workshop 2026", confirmed with yt-dlp): Lakshwin Shreesha "Extending Iterated, Spatialized Prisoners' Dilemma and Multicellularity", Ben Hartl "On Growth, Form, & Function: Reusable Regulatory Handles Control Phenotypic Variation", Chris Fields "How much can we get from fundamental symmetries", Robert Chis Ciure "Odds and ends", Federico Pigozzi "The Functional Agency Ratchet", Hananel Hazan "Do LLMs Pursue Goals?", Group Discussion #2. The private playlist entry (0rXZY38u1mw) is still private. 2 new Crossref papers, both preprints on Preprints.org: Kaufman and Levin, "“God Might Give It to Prince”: On the Origin of Talent and the Receiver Theory of Genius" (DOI registered 12/16), and Levin and Bongard, "It Doesn’t Take Much: Latent Computation and Basal Cognition in Minimal Systems" (12/14). 8 X posts: Kaufman preprint quote post (12/15), A few quotes on top of my nature photos blog link (12/15, link only), "Final version is out" Pezzulo paper (12/15; the paper was already in the feed from 12/8), Bongard preprint (12/14), "The first post explaining Anthrobots" (12/14), day-2 symposium playlist (12/13, 6:20 PM ET), Other Labs of Interest + Andrea Roli (12/12), On artificial beings blog link (12/11, link and picture only). Skipped #NaturePhotography posts (12/13, 12/17). t.co links expanded from the X API expanded_url.
- Blog: added 3 thoughtforms.life posts he linked on X, with real published dates from the WordPress REST API: A few quotes on top of my nature photos: (2023-11-21, post 1871, modified 2026-08-17), Meet the Anthrobots (2023-11-30, post 2037, modified 2026-12-14, the day he shared it), On artificial beings (2023-12-09, post 2405). All are 2023 posts; refresh.py did not miss anything new. No code change needed.
- Captions: pulled with the vaulted-cookie yt-dlp method for all 7 videos (en-orig), first try, with 25 s spacing; no "Sign in to confirm you're not a bot" errors this week. Transcripts in raw/transcripts/ (HTML entities unescaped), read in full. 7 video pages written; all 76 quotes checked word for word against the captions with a script, with &t= timestamps within 5 s. Speakers labeled from titles and captions; Levin's, Fields's and Chis-Ciure's lines in Q&A and discussion attributed from context and marked so. Shreesha's work labeled published (title not given in the talk); Levin's Physarum result labeled from a never-published preprint; Hazan's sandbox-agents account labeled, in his words, a report and not a scientific paper, not checked by this site; Pigozzi's and Hartl's results labeled computer simulations with no paper named.
- index.md, whats-new.md, topic hubs (ai-and-biology, bioelectricity, cognition-in-cells, control-and-energy, mind-body, platonic-space-and-ingressing-minds, regeneration, xenobots-and-anthrobots), the symposium introduction page (day-2 links) and the robert-chis-ciure entity page (new talk; his search-efficiency figures differ from the 2026-11-18 roundtable, both reported as said) updated. Companies tracker: no change.
- check.py --links: ERRORS 0 (warnings only: 403/406 from publisher and lab sites, unresolved wikilinks in SCHEMA.md and log.md). Published to GitHub Pages: gh-pages 22154c3 (CNAME and .nojekyll kept); live site confirmed serving the new build (home page identical to site/dist). Wiki source on main: acdf362.

## [2026-12-24] weekly refresh
- Feed: 1 new video on the lab channel: Michael Levin, "The origins of Natural, Synthetic, and Hybrid Agents" (2026-12-23, 46 min). 2 new Crossref papers (both DOI registered 2026-12-18): Pai, Traer, Sperry, Zeng and Levin, "Behavioral, physiological, and transcriptional mechanisms of memory in a synthetic living construct" (*Science Advances*, peer-reviewed), and Witkowski, Doctor, Colognese, Ishihara and Levin, "Latent Agency in Large Language Models" (Preprints.org, preprint, not yet peer-reviewed). 3 original X posts: Quotes to think about #2 blog link (2026-12-20, link only), "Latent Agency in Large Language Models" preprint announcement with full abstract (2026-12-18 ET, full note_tweet text, t.co expanded), and "A Short Dialog between an Applicant who doesn’t believe in free will and a hiring manager at a software company" blog link (2026-12-17 ET, link only). Skipped #NaturePhotography posts (12/17, 12/19, 12/21).
- Captions: pulled with the vaulted-cookie yt-dlp method for EpI61CujzJo (en-orig, 1,378 clean lines), read in full and saved to raw/transcripts/2026-12-23-EpI61CujzJo.txt. Video page videos/2026-12-23-origins-of-natural-synthetic-hybrid-agents.md written with 11 verbatim quotes verified against the transcript.
- index.md, whats-new.md and topic hubs (ai-and-biology, bioelectricity, cognition-in-cells, platonic-space-and-ingressing-minds, regeneration, xenobots-and-anthrobots) updated. Companies tracker: no change (talk repeats the existing disclosure of four licensing companies without naming new ones).
- check.py --links: ERRORS 0. Published to GitHub Pages: gh-pages fe19840 (CNAME and .nojekyll kept). Wiki source on main: 6a67068.

## [2026-12-31] weekly refresh
- Feed: 2 new videos on the lab channel: Michael Levin, "Diverse Intelligence: a primer on science relevant to philosophy and law" (2026-12-25, 56 min), and Matthew Watkins, "Scattered reflections on ontological hospitality" (2026-12-24, 74 min, guest talk). 1 new Crossref paper (DOI registered 2026-12-28): Beaulieu, Blackiston, Murugan, Levin and Bongard, "Automating Biophysical Simulations Across the Tree of Life" (Preprints.org, preprint, not yet peer-reviewed); refresh.py missed it because Levin's ORCID isn't on the Crossref record, so it was verified with Crossref and added by hand. 2 original X posts: "Automating Biophysical Simulations Across the Tree of Life" preprint announcement with full abstract (2026-12-29 ET, full note_tweet text, t.co expanded), and "Exploring. Audio on." with 3 attached videos (2026-12-25 ET). Skipped #NaturePhotography post (12/21); no replies or reposts counted. No new thoughtforms.life posts.
- Captions: pulled with the vaulted-cookie yt-dlp method for ryoaE7RAkrc (en-orig, 1,645 clean lines) and ZOBsr18iiv8 (en-orig, 2,113 clean lines), read in full and saved to raw/transcripts/2026-12-25-ryoaE7RAkrc.txt and raw/transcripts/2026-12-24-ZOBsr18iiv8.txt. Video pages videos/2026-12-25-diverse-intelligence-primer-philosophy-law.md and videos/2026-12-24-scattered-reflections-ontological-hospitality-matthew-watkins.md written with 10 verbatim quotes each, verified against the transcripts. Levin's lines in the Watkins discussion attributed from context and marked so.
- index.md, whats-new.md and topic hubs (ai-and-biology, bioelectricity, cognition-in-cells, mind-body, platonic-space-and-ingressing-minds, regeneration, xenobots-and-anthrobots) updated. Companies tracker: no change (Levin repeats the existing disclosure of companies that licensed the lab's inventions without naming new ones; the organizations in Watkins's talk are not presented as Levin lab companies).
- check.py --links: ERRORS 0. Published to GitHub Pages: gh-pages 9dc4bcd (CNAME and .nojekyll kept); live site confirmed serving the new build. Wiki source on main: 6225567.
