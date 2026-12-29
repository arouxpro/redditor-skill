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

- [arXiv:2601.20546](https://arxiv.org/abs/2601.20546): the word task rewards novelty without appropriateness, and random words can outscore strong models. This is why the skill checks hard constraints.
- [arXiv:2606.27443](https://arxiv.org/abs/2606.27443): low agreeableness helps when limited to one bounded critic role, not as a team-wide trait. It favors the critic in a *lead* position, which differs from the last-speaker result above.
- [arXiv:2604.18005](https://arxiv.org/abs/2604.18005): adding agents does not guarantee more diverse ideas; interaction structure can shrink diversity.
- [PersonaLLM, arXiv:2305.02547](https://arxiv.org/abs/2305.02547): source of the "You are a character who is ..." persona format.

## What this skill adds

The persona, the turn order, and the two rounds follow the paper. The persona-free Opener, listing taken moves, breaking the shared assumption, and the constraint check are this skill's own design and were not tested by the paper.
