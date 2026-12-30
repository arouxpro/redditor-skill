# redditor-skill

A `/redditor` skill for more original ideas from coding agents. It makes two agents argue over a creative brief and gives the last word to the Redditor: curious, disciplined, and unwilling to just agree.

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

Hard constraints help. A full run makes five agent calls and takes about two minutes. Add "quick" for a faster two-call version with safer ideas.

## How it works

1. **Opener** answers the brief.
2. **Redditor** calls out the obvious moves and answers with different ones.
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

Somewhat, on small tests. AI judges compared its ideas blind with a plain prompt's, on nine briefs:

| Compared with a plain prompt | Skill preferred |
|---|---|
| More original | 50 of 54 judgments |
| Better overall | 42 of 54 |
| More workable | 26 of 54 |

It also repeated itself less: about 13 distinct concepts in 15 ideas, against 9 for the plain prompt.

Those numbers are from before the repair step was added. With it, the skill won 14 of 18 on originality and 11 of 18 overall.

**Reasons for caution**

- **No humans judged it.** One AI model family wrote and judged everything, and [AI judges are unreliable on creativity](https://arxiv.org/abs/2608.23705).
- **It didn't always win.** In a later test on a single prompt, it roughly tied a plain prompt on originality (13 of 24). It lost to one agent given the same number of calls (5 of 24), though it won overall (18 of 24).
- **The personality may not be what helps.** Removing it made no clear difference in our tests. The steps probably do most of the work.
- **The main paper tested word lists,** not names, stories, or campaigns.
- **Some research points the other way.** [Keluskar et al. (2026)](https://arxiv.org/abs/2606.27443) found that disagreeable agents did worse on open-ended team research.

[Full results, limits, and all the papers](references/research.md).
