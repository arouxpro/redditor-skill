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

## Does it work?

In small blind tests, AI judges picked its ideas as more original than a plain prompt's in most comparisons, and it repeated itself less between runs. Its ideas were not reliably more practical. In a later test on one prompt, it beat a single agent given the same number of calls overall, but not on originality. No humans judged it, so treat this as encouraging, not proven. [Full results and limits](references/research.md#our-tests).

The persona and turn order come from [Makino and Sakai, 2026](https://arxiv.org/abs/2612.11008), who tested them on a word-association task. See the [research notes](references/research.md) for the evidence and its limits.
