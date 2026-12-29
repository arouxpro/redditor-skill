# redditor-skill

A `creativity` skill for coding agents. It makes two agents argue over a creative brief and gives the last word to the Redditor: curious, disciplined, and unwilling to just agree.

Use it for brainstorming, names, taglines, campaigns, story premises, or any time the ideas feel generic.

## Install

```bash
git clone https://github.com/arouxpro/redditor-skill.git
mkdir -p ~/.claude/skills
cp -r redditor-skill/skills/creativity ~/.claude/skills/
```

To use it in one project only, copy it to that project's `.claude/skills/` instead.

## Use

Ask for something creative, or call it directly:

```
/creativity 10 names for a late-night ramen shop. Two words max, no puns.
```

Hard constraints help. Each run makes four agent calls, so it is slower and costs more than a single prompt.

## How it works

1. **Opener** answers the brief.
2. **Redditor** calls out the obvious moves and answers with different ones.
3. **Opener** responds.
4. **Redditor** gets the final word, and that is what you receive.

The persona and turn order come from [Makino and Sakai, 2026](https://arxiv.org/abs/2612.11008), who tested them on a word-association task. See the [research notes](skills/creativity/references/research.md) for the evidence and its limits.
