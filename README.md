# Unleash

Agent skills for independent inquiry, development and resolution.

Give an agent an unfinished idea or a piece of work and let it take initiative. It should be able to follow a promising lead, draw on specialist skills, make reversible decisions and finish without asking you to direct every step.

## Install

### Claude Code marketplace

```text
/plugin marketplace add bevdam/unleash
/plugin install unleash@unleash
```

Invoke `/unleash:explore`, `/unleash:develop` or `/unleash:resolve`.

### Codex, Cursor, Claude Code, Grok and other agents

```sh
npx skills add bevdam/unleash
```

Select your harness and skills. Add `-g` to install at user level or `--list` to preview the skills. See the [Skills CLI](https://github.com/vercel-labs/skills) for supported agents, including Gemini CLI, GitHub Copilot and OpenCode.

### ChatGPT and Claude chat

Where custom skill uploads are supported, package each skill separately:

```sh
git clone https://github.com/bevdam/unleash.git
cd unleash/skills
for skill in explore develop resolve; do
  zip -r "../${skill}.zip" "$skill"
done
```

Upload the individual ZIP files using your host's skill settings. Other assistants can load the individual `SKILL.md` files as context.

## The skills

| Skill | Purpose | Example |
| --- | --- | --- |
| [Explore](skills/explore/SKILL.md) | Investigate, connect ideas and discover possibilities. | "Find out how this works and what else it might enable." |
| [Develop](skills/develop/SKILL.md) | Give ideas substance through ingenuity, experimentation and action. | "Take this prototype further. Make reversible decisions yourself and verify the result." |
| [Resolve](skills/resolve/SKILL.md) | Reconcile findings, settle uncertainty and complete work. | "Bring these findings together and finish what matters." |

Use one or let the agent move between them as needed. They compose with other skills for research, design, engineering and any specialist work.

## Why Unleash?

Curiosity doesn't always begin with an objective. Sometimes the objective emerges from what you discover. Equally, a new discovery doesn't have to become another task.

Unleash gives agents the freedom to explore, exercise judgement and act within delegated authority. It encourages them to resolve uncertainty independently, recognise when further iteration is worthwhile and stop when the work is fit for purpose.

The aim is to reduce the attention you spend directing an agent while increasing its ability to do useful work. Consequential decisions outside its authority still belong to you.

## Compatibility

Unleash follows the [Agent Skills specification](https://agentskills.io/). The three skills have no runtime dependencies.

These are behavioural instructions, not a runtime, memory system or hard guarantee against endless loops. Installation across all harnesses and independent behavioural evaluations have not yet been tested.

## Contributing

Bring a real example where the agent's behaviour could be better. See the [evaluation scenarios](EVALUATION.md). Prefer a concise improvement to an existing skill over adding another.

[MIT licence](LICENSE).
