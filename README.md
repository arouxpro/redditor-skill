# redditor-skill

A `/redditor` skill for more original ideas from coding agents. It makes two agents argue over a creative brief and gives the last word to the Redditor: the annoying prick in the comments who calls out every little detail and has to come up with something different.

Use it for brainstorming, names, taglines, campaigns, story premises, or any time the ideas feel generic.

## Install

```bash
git clone https://github.com/arouxpro/redditor-skill ~/.claude/skills/redditor
```

Start a new session if `/redditor` doesn't show up. To update, run `git -C ~/.claude/skills/redditor pull`.

## Use

Ask for something creative, or call it directly:

```
/redditor 10 names for a late-night ramen shop. Two words max, no puns.
```

Hard constraints help. A full run makes six agent calls and takes about two minutes. Add "quick" for a faster two-call version with safer ideas.

## How it works

1. **Opener** answers the brief.
2. **Redditor** is the annoying prick in the comments. It answers with different ideas while a second copy quotes the Opener's back and calls out every little detail.
3. **Opener** responds.
4. **Redditor** gets the final word.
5. **Repair** fixes ideas that break your constraints or are too big to pull off, and changes nothing else.

## Why it makes ideas more original

Ask a model for original ideas several times and you tend to get the same few back. [Deng, Brucks and Toubia (2026)](https://arxiv.org/abs/2602.20408) trace this partly to fixation: the model gets stuck near its first ideas. Each part of the skill pushes against that.

| What the skill does | Why it should help | Evidence |
|---|---|---|
| Gives the last word to someone curious, blunt, and disciplined | An agreeable second agent polishes the first agent's ideas. This one replaces them. | [Makino and Sakai (2026)](https://arxiv.org/abs/2612.11008) tried all 1,024 pairs of high/low Big Five personas on a word-association task. In 17 of the 18 best pairs, the second agent had this personality. |
| Names the move behind each idea and bans it | New wording on an old idea no longer counts as new. | Our own design. The closest research is Deng et al., where step-by-step reasoning reduced fixation. |
| Finds the assumption the ideas share, then breaks it | Ideas can differ from each other and still all sit inside the same box. | Our own design, not tested separately. |
| Uses fresh agents that disagree | Agents that drift toward agreement lose variety. | [Chen et al. (2026)](https://arxiv.org/abs/2604.18005) found that how agents interact can collapse diversity, and recommend preserving independence and disagreement. |
| Repairs ideas in a separate step | Checking while inventing makes ideas timid. | In our tests, a strict check inside the Redditor's prompt won on originality in only 3 of 18 judgments. |

## Does it work?

**Yes, for originality and variety, as judged by AI.** Judges also liked its ideas better overall. The trade-off is that the ideas are harder to use as they are.

We tested it on 60 new briefs written by a separate model, with the pass rules fixed in advance. Judges compared sets blind. "Four tries" is one agent that makes four attempts and picks its best ideas, using the same number of calls as the skill.

| Briefs won, lost, tied | vs. a plain prompt | vs. four tries |
|---|---|---|
| More original | **52, 2, 6** | **53, 5, 2** |
| Better overall | **37, 7, 16** | **36, 15, 9** |
| More workable | 17, 36, 7 | 16, 37, 7 |

The two wins over a plain prompt were the main tests, and both passed (p < 0.001). The other columns and rows are supporting results.

- **More variety.** In an earlier round of 16 briefs, it had more distinct ideas than a plain prompt on 14 and fewer on 1. Against four tries it was 13 and 0.
- **It follows the rules.** All 300 ideas kept to the word limits and banned words, checked by a program. A plain prompt managed 286.
- **Weakest on names.** They were more original, but no better overall than a plain prompt's.

**Limits**

- **The nitpicking is newer than these numbers.** On 32 more briefs, the nitpicking version showed no clear difference from the version tested above: more original on 17 and less on 9, better overall on 13 and worse on 14. It looked stronger on practical ideas and weaker on taglines.
- **Some callouts are wrong.** An AI fact-check marked 34 of 686 complaints (5%) as wrong.
- **No humans judged it.** AI models from one family wrote and judged everything, and [AI judges are unreliable on creativity](https://arxiv.org/abs/2608.23705).
- **Expect to edit.** Judges found its ideas less workable than either alternative's.
- **Check that ideas are new.** An earlier version answered a board game brief with Memory and Slapjack. The skill now tells the Redditor to reject well-known things, but it works from memory and doesn't search.
- **The personality may not be what helps.** Removing it made no clear difference in our tests. The steps probably do most of the work.
- **Some research points the other way.** [Keluskar et al. (2026)](https://arxiv.org/abs/2606.27443) found that disagreeable agents did worse on open-ended team research, and the paper the personality comes from tested only word lists.

[Full results, limits, and all the papers](references/research.md).
