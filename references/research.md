# Research notes

Compiled from the first page of the main paper plus search-indexed excerpts. The full PDFs were not read, so check figures against the source before citing them.

## Main source

Makino and Sakai (Toyota Central R&D Labs), *Optimizing LLM Personas for the Two-Agent Divergent Association Task*, [arXiv:2612.11008](https://arxiv.org/abs/2612.11008), December 2026.

**Setup.** Two agents alternate for two rounds (a1, a2, a1, a2), each naming ten words that are as unrelated as possible. Only a2's final list is scored, by average semantic distance. All 1,024 pairs of high/low Big Five personas were raced on Gemma 4 26B A4B.

**Findings**

- 18 pairs survived. In 17, the second agent was extroverted, antagonistic, conscientious, emotionally stable, and open to experience.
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
- The surviving pairs also beat rejected pairs on Qwen3.6-35B-A3B (AUC 0.866) and Claude Opus 5 (AUC 0.760). Three other models showed no significant difference.

## Claims to avoid

- **"80% more creative."** Not found in the material reviewed. Top scores are in the low 80s, which may be where the number comes from, but a score is not a percentage gain. The measured trait effects are a few points.
- **"Disagreeableness is the key."** Openness had the larger effect. Low agreeableness was second.
- **"Works on every model."** Three of the five transfer models showed no significant difference.
- **"Proven for real creative work."** The paper tests word lists. Extending it to other tasks is listed as future work.

## Related work

- [arXiv:2601.20546](https://arxiv.org/abs/2601.20546): the word task rewards novelty without appropriateness, and random words can outscore strong models. This is why the skill has a repair step.
- [arXiv:2606.27443](https://arxiv.org/abs/2606.27443): low agreeableness helps when limited to one bounded critic role, not as a team-wide trait. It favors the critic in a *lead* position, which differs from the last-speaker result above.
- [arXiv:2604.18005](https://arxiv.org/abs/2604.18005): adding agents does not guarantee more diverse ideas; interaction structure can shrink diversity.
- [PersonaLLM, arXiv:2305.02547](https://arxiv.org/abs/2305.02547): source of the "You are a character who is ..." persona format.

- [arXiv:2510.01171](https://arxiv.org/abs/2510.01171): asking for several answers with probabilities reported 1.6-2.1x more diversity in creative writing. A single-call alternative.
- [arXiv:2602.20408](https://arxiv.org/abs/2602.20408): step-by-step prompting reduced fixation, and combining it with ordinary-person personas gave the most diverse ideas.
- [arXiv:2605.17885](https://arxiv.org/abs/2605.17885): GPT-4.1 teams beat single agents on creativity (d = 0.52); structures that raised novelty lowered usefulness.
- [arXiv:2609.00683](https://arxiv.org/abs/2609.00683): ordinary debate raised quality but reduced variety; giving agents different ways of thinking restored it.
- [arXiv:2609.04217](https://arxiv.org/abs/2609.04217) and [arXiv:2611.17610](https://arxiv.org/abs/2611.17610): at equal cost, multi-agent setups often show no consistent advantage, mostly on reasoning tasks.
- [arXiv:2603.19087](https://arxiv.org/abs/2603.19087): borrowing from another field helped only the strongest models, and only when the field was very distant.
- [arXiv:2608.23705](https://arxiv.org/abs/2608.23705) and [arXiv:2508.05470](https://arxiv.org/abs/2508.05470): AI judges are unreliable for creativity. This limits the tests below.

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

**What this means**

- On the nine briefs the gain was in originality and variety, not practicality. The single-prompt round did not repeat that gain; there it was in fun and overall preference.
- The persona made no clear difference here. The steps (list the taken moves, find the shared assumption, use new moves) probably do most of the work. It stays because the paper supports it and it did no visible harm.
- Results vary by brief. Short names gained originality but lost on workability.

**Limits.** One model family wrote and judged everything. Judgments are not independent, there were no human raters, and nobody tried the ideas in real life. Rounds 2 and 3 called the prompts directly, not through the installed skill.

## What this skill adds

The persona, the turn order, and the two rounds follow the paper. The persona-free Opener, listing taken moves, breaking the shared assumption, and the repair step are this skill's own design and were not tested by the paper.
