# Research notes

Compiled from abstracts and search-indexed excerpts. The full papers were not read, so check figures against the source before citing them. In December 2026 every paper below was looked up again to confirm that it exists and that its main claim is described correctly. Figures that could not be confirmed that way are marked.

## Main source

Hiroya Makino and Hiroyuki Sakai (Toyota Central R&D Labs), *Optimizing LLM Personas for the Two-Agent Divergent Association Task*, [arXiv:2612.11008](https://arxiv.org/abs/2612.11008), December 2026. Accepted to IEEE ICA 2026.

**Setup.** Two agents alternate for two rounds (a1, a2, a1, a2), each naming ten words that are as unrelated as possible. Only a2's final list is scored, by average semantic distance. All 1,024 pairs of high/low Big Five personas were raced on Gemma 4 26B A4B.

**Findings**

- 18 pairs survived. In 17, the second agent was extroverted, antagonistic, conscientious, emotionally stable, and open to experience.
- Openness had the largest main effect, followed by low agreeableness and conscientiousness.
- The surviving pairs also beat rejected pairs on two of five other models, the two most sensitive to persona.

**Figures not reconfirmed.** These come from an earlier reading of the paper's first page and excerpts.

- Top pairs averaged about 82.6 to 83.5.
- Estimated main effects for the second agent's traits, in points:

| Trait (high vs. low) | Effect |
|---|---|
| Openness | +2.32 |
| Agreeableness | -1.36 |
| Conscientiousness | +1.26 |
| Extraversion | +0.54 |
| Neuroticism | -0.07 |

- Position matters: one persona scored 75.33 as first agent with no history and 82.60 as second agent on its final turn.
- AUC for surviving vs. rejected pairs on those two models: 0.866 and 0.760. The other three models showed no significant difference.

## Claims to avoid

- **"80% more creative."** Not found in the material reviewed. Top scores are in the low 80s, which may be where the number comes from, but a score is not a percentage gain. The measured trait effects are a few points.
- **"Disagreeableness is the key."** Openness had the larger effect. Low agreeableness was second.
- **"Works on every model."** Three of the five transfer models showed no significant difference.
- **"Proven for real creative work."** The paper tests word lists. Extending it to other tasks is listed as future work.

## Related work

**The task and the persona format**

- Olson et al. (2021), *Naming unrelated words predicts creativity*, [PNAS](https://doi.org/10.1073/pnas.2022340118): the human study that introduced the Divergent Association Task. Scores correlated with established creativity tests. The authors say it measures only a sliver of creativity.
- Nakajima, Zuiderveld and Pezzelle (2026), *Beyond Divergent Creativity*, [arXiv:2601.20546](https://arxiv.org/abs/2601.20546): the task rewards novelty and ignores appropriateness. Leading models scored below two baselines with no creative ability. This is why the skill has a repair step.
- Jiang et al. (2023), *PersonaLLM*, [arXiv:2305.02547](https://arxiv.org/abs/2305.02547): source of the "You are a character who is ..." persona format.

**Why models repeat themselves**

- Deng, Brucks and Toubia (2026), *Examining and Addressing Barriers to Diversity in LLM-Generated Ideas*, [arXiv:2602.20408](https://arxiv.org/abs/2602.20408): step-by-step prompting reduced fixation, and combining it with ordinary-person personas gave the most diverse ideas.
- Zhang et al. (2025), *Verbalized Sampling*, [arXiv:2510.01171](https://arxiv.org/abs/2510.01171): asking for several answers with their probabilities gave 1.6-2.1x more diversity in creative writing. A single-call alternative to this skill.
- Liu et al. (2026), *Assessing the Effect of Cross-Domain Mapping on Creativity in Humans and Large Language Models*, [arXiv:2603.19087](https://arxiv.org/abs/2603.19087): borrowing from another field had no significant effect on models overall. The most capable ones benefited when the field was distant enough.

**When several agents help**

- Hu et al. (2026), *Multi-agent AI systems outperform human teams in creativity*, [arXiv:2605.17885](https://arxiv.org/abs/2605.17885): the best GPT-4.1 team beat a single agent on creativity (d = 0.52). Structures that raised novelty tended to lower usefulness.
- Chen et al. (2026), *Diversity Collapse in Multi-Agent LLM Systems*, [arXiv:2604.18005](https://arxiv.org/abs/2604.18005): the way agents interact can shrink the diversity of ideas. The authors recommend preserving independence and disagreement.
- Nguyen et al. (2026), *Creative Generation via Multi-Agent Debate: Does Debate Suppress Diversity?*, [arXiv:2609.00683](https://arxiv.org/abs/2609.00683): ordinary debate made separate runs less varied. Giving agents different ways of thinking increased variety and kept the quality.

**Evidence against this approach**

- Keluskar, Bhattacharjee and Liu (2026), *When Does Personality Composition Matter for Multi-Agent LLM Teams?*, [arXiv:2606.27443](https://arxiv.org/abs/2606.27443): low agreeableness substantially hurt open-ended research collaboration and bargaining, and had little effect on coding. Most of their teams shared one personality. This skill uses a single disagreeable agent for two turns, which is a different setup but not proof against the problem.
- [arXiv:2609.04217](https://arxiv.org/abs/2609.04217), *At Equal Inference Cost, Multi-Agent Structure Does Not Beat a Single Frozen Agent*, and [arXiv:2611.17610](https://arxiv.org/abs/2611.17610), *More Agents, More Samples, or More Thinking?*: at equal cost, multi-agent setups showed no consistent advantage. The second pools 516 configurations from nine studies and measures accuracy, not creativity.
- [arXiv:2608.23705](https://arxiv.org/abs/2608.23705), *The Limits of Automatic Evaluation of Creativity in Large Language Models*, and [arXiv:2508.05470](https://arxiv.org/abs/2508.05470), *Rethinking Creativity Evaluation*: AI judges are unreliable for creativity. The first found they favor AI-written stories. This limits the tests below.

## Our tests

December 2026. Nine briefs in three rounds, three runs per method. AI judges compared sets blind, once in each order, so each score is out of 18 judgments from 9 pairs. Later rounds used new briefs.

**Four turns vs. a plain prompt** (before the repair step)

| Round | More original | More workable | Better overall |
|---|---|---|---|
| 1, through the real command | 18/18 | 9/18 | 18/18 |
| 2 | 18/18 | 11/18 | 14/18 |
| 3 | 14/18 | 6/18 | 10/18 |

Round 1 also compared it with a single prompt that writes out 20 ideas, drops the likely ones, and keeps 5: 16/18 original, 9/18 workable, 17/18 overall.

**Repetition.** Distinct concepts among 15 ideas from three runs, averaged over nine briefs: about 13 with the skill, 9 with a plain prompt.

**Design choices**

| Change | Result | Decision |
|---|---|---|
| Separate repair step, vs. none | 16/18 overall, 14/18 workable, 6/18 original | Added |
| Repaired version vs. plain prompt | 11/18 overall, 7/18 workable, 14/18 original | |
| Strict check inside the Redditor's prompt | 15/18 workable but 3/18 original, 7/18 overall | Rejected |
| Four turns vs. two (no repair) | 16/18 original, 3/18 workable, 6/18 overall | Two turns offered as quick mode |
| With the persona vs. without | 11/18 original, 8/18 overall | No clear difference |

**One open-ended prompt, equal cost**

A later round used one prompt ("make a Roblox stud inspired mythical animal"), six creatures per method, 24 AI judgments per comparison.

| `/redditor` vs. | More original | More fun | Better overall |
|---|---|---|---|
| Plain prompt | 13/24 | 24/24 | 19/24 |
| One agent, five calls (four tries, pick best) | 5/24 | 24/24 | 18/24 |
| One call that lists and avoids obvious moves | 6/24 | 24/24 | 19/24 |
| Redditor borrowing from an unrelated field | 16/24 | 14/24 | 15/24 |
| Thinking styles instead of the persona | 18/24 | 13/24 | 11/24 |

Distinct concepts among six creatures (AI count, two passes): borrowing from a field 6 and 6; one structured call 5 and 5; five-call agent 3 and 4; plain, `/redditor`, and thinking styles 3 and 3.

- The two-agent process beat an equal-cost single agent overall and on fun, but lost on judged originality.
- Judges saw one pair at a time, so they could not see repetition. Most plain and five-call results were the same grey beast living under the baseplate.
- `/redditor` repeated itself too: three of its six creatures were music boxes.
- Borrowing from an unrelated field gave the most variety but was judged less original and slightly worse overall. The process was left unchanged after this single prompt.

**Three larger rounds**

92 new briefs in all: names, taglines and poster lines, practical ideas, and premises or concepts. Five ideas per set. Sonnet wrote everything; Opus and Haiku judged blind, each pair in both orders. "Best of four" is one agent's four tries plus a call that picks the best five, the same number of calls as the skill.

Plans, briefs, and pass rules were fixed before each round. The unit is the brief, not the judgment: two-sided sign test, ties dropped, Holm correction. Results are briefs won-lost-tied.

The *earlier version* is the skill before one sentence was added to the Redditor's step 4. The *current version* tells it to reject ideas that are already well known or would suit a different brief just as well.

| Round | Briefs | Runs per brief | Bar |
|---|---|---|---|
| A | 16 | 2 | p < 0.05 |
| B | 16 | 2 | p < 0.05 |
| C | 60, written by Opus | 1 | p < 0.01 |

Main tests:

| Round | Version | Test | Result | Corrected p | |
|---|---|---|---|---|---|
| A | Earlier | More original than plain | 13-3-0 | 0.085 | Not shown |
| A | Earlier | Better overall than plain | 9-5-2 | 0.85 | Not shown |
| A | Earlier | More original than best of four | 9-4-3 | 0.80 | Not shown |
| A | Earlier | Better overall than best of four | 5-7-4 | 0.85 | Not shown |
| B | Earlier | More distinct concepts than plain | 16-0-0 | < 0.001 | Supported |
| B | Earlier | More distinct concepts than best of four | 14-0-2 | < 0.001 | Supported |
| B | Earlier | More original than plain | 11-3-2 | 0.057 | Not shown |
| C | Current | More original than plain | 52-2-6 | < 0.001 | Supported |
| C | Current | Better overall than plain | 37-7-16 | < 0.001 | Supported |
| C | Earlier | More original than plain | 43-10-7 | < 0.001 | Supported |
| C | Earlier | Better overall than plain | 28-15-17 | 0.066 | Not shown |

Side measures for the current version (p values not corrected):

| Round | Compared with | Measure | Result | p |
|---|---|---|---|---|
| C | Plain | More workable | 17-36-7 | 0.013, worse |
| C | Best of four | More original | 53-5-2 | < 0.001 |
| C | Best of four | Better overall | 36-15-9 | 0.005 |
| C | Best of four | More workable | 16-37-7 | 0.005, worse |
| B | Plain | More distinct concepts | 14-1-1 | 0.001 |
| B | Best of four | More distinct concepts | 13-0-3 | < 0.001 |
| B | Earlier version | More original | 10-2-4 | 0.039 |
| B | Earlier version | Better overall | 8-4-4 | 0.39 |

- **Round C was an extra look.** Round B's plan said it would be the last round. Round C was added afterwards to get a firmer answer, so it used more briefs and a stricter bar, and was judged on its own data only.
- **The rule for adopting the new sentence changed.** Round B required it to beat the earlier version overall, and it did not. Round C's rule, set before its data, was to pass both main tests against a plain prompt.
- **Both judges leaned the same way in round C.** Opus and Haiku preferred the current version to a plain prompt on originality (93% and 87% of judgments) and overall (78% and 65%).
- **By type, better overall than plain:** lines 11-0-4, ideas 12-2-1, premises 9-1-5, names 5-4-6.
- **Eight odd briefs.** Some round C briefs asked for a name or tagline in one long sentence. They were kept. Without them the main results are the same.
- **Constraints, round C:** ideas within the word limit and banned words were 300 of 300 for both versions, 299 for best of four, and 286 for a plain prompt.
- **Why the sentence was added.** The earlier version avoided moves in its own transcript but not things that already exist. It answered a board game brief with Memory, Slapjack, and similar games.
- **Installed command.** Six runs, three per version: full runs made five calls in order and quick mode made two.

**Nitpicking Redditor**

Every result above is from before the Redditor called out every little detail. Two drafts that nitpicked and invented in one call were tried first on four briefs (turns 1 and 2 only, two blind Opus judgments per pair). Judges preferred the earlier version's originality in 6 of 8 and 8 of 8 judgments, so the nitpicking moved to its own agent and the tested idea prompts were left word for word.

That version then ran the full process, repair included, on 32 new briefs written by Opus. Sonnet wrote; Opus and Haiku judged blind, each pair in both orders. The pass rules were fixed before the run. Results are briefs won-lost-tied against the version without callouts:

| Measure | Result | p |
|---|---|---|
| More original | 17-9-6 | 0.17 |
| More workable | 10-15-7 | 0.42 |
| Better overall | 13-14-5 | 1.00 |

- **No clear difference.** It met the rule for adoption, which was not to lose clearly on originality or overall. That does not prove the two versions are equal.
- **By type, better overall:** ideas 6-1-1, premises 5-2-1, names 2-4-2, lines 0-7-1. Looked at after the fact, with eight briefs each, so treat the weakness on taglines as a warning and not a finding.
- **Installed command.** One full run made all six calls, plus one needless helper that only waited, and one quick run made two.
- **Callout accuracy.** Opus fact-checked the callouts on the same 32 sets of ideas: 34 of 686 complaints (5%) were wrong, against 69 of 866 (8%) for the one-call draft. By brief the share of wrong complaints was lower on 19, higher on 10, and even on 3 (p = 0.14), so the improvement is likely but not certain. Typical errors were shaky grammar rulings and missing something the idea already said.

**What this means**

- Originality and variety are the best-supported gains, and the current version was also preferred overall. Practicality got worse, not better.
- On the first nine briefs the gain was in originality and variety, not practicality. The single-prompt round did not repeat that gain; there it was in fun and overall preference.
- The persona made no clear difference here. The steps (list the taken moves, find the shared assumption, use new moves) probably do most of the work. It stays because the paper supports it and it did no visible harm.
- Results vary by brief. Short names gained originality but lost on workability.

**Limits.** One model family wrote and judged everything. Judgments are not independent, there were no human raters, and nobody tried the ideas in real life. Apart from round 1 and the six command runs, the tests called the prompts directly, not through the installed skill.

## What this skill adds

The persona, the turn order, and the two rounds follow the paper. The persona-free Opener, listing taken moves, breaking the shared assumption, and the repair step are this skill's own design and were not tested by the paper.
