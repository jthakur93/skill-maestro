# 🎼 Skill Maestro

**One prompt. The right skills. Expert output.**

You've installed dozens of Claude skills, maybe hundreds. Claude still uses them one at a time, and when five of them sound alike it often picks the wrong one.

Skill Maestro conducts them like an orchestra. Give Claude a real task and it works out the stages an expert would go through, assigns the best skill you have to each stage, runs them in order, and refines the result against every skill's quality standards before you see it.

```
You:     make this week's 3 reels about AI tools for marketers
Maestro: Plan (assuming Instagram): brand-profile → hook-writer → reels-script → caption-writer → hashtag-strategy, then a quality pass.
         …
         Built with: brand-profile, hook-writer, reels-script, caption-writer, hashtag-strategy.
```

## Why it's different

| Without Maestro | With Maestro |
|---|---|
| One skill used, the rest ignored | A chain of the right skills, one per expert stage |
| Picks whichever description sounds loudest | Picks by fit: the specific beats the general, and insistent descriptions don't win just for being insistent |
| Three overlapping SEO skills fight each other | One skill per stage, with overlaps removed |
| Skips a skill's prerequisites (brand profile, voice) | Follows them, at the depth the task deserves |
| Breaks halfway when a plugin isn't connected | Checks every skill can run first, with a fallback if one can't |
| Asks you questions at every step | Asks for everything it needs once |
| No one checks the whole | A final pass against a merged quality checklist |

## How it works

1. **Size the task**: skip, light, standard or polished. Quick questions stay quick.
2. **Write the brief**: what you'll get, who it's for, the goal, the inputs and the constraints.
3. **Break it into expert stages**: context → research → strategy → craft → platform fit → polish → verify.
4. **Pick one installed skill per stage.** It follows declared prerequisites, lets plugins that route themselves handle their own area, and checks connectors and credits.
5. **Gather inputs once**, then show a one-line plan. It asks before anything that posts, sends, spends or publishes.
6. **Run the chain**, carrying decisions and constraints from stage to stage.
7. **Refine and deliver.** A merged quality checklist, read from the real audience's point of view, with at most two revision passes.

It works with any skill library, from a handful of built-ins to 300+ plugin skills. With a thin library, the expert stages and the final quality pass still lift the output.

## Install

**Claude apps:** download [`skill-maestro.skill`](https://github.com/jthakur93/skill-maestro/raw/main/dist/skill-maestro.skill) and upload it wherever you manage your skills.

**Claude Code:**
```bash
git clone https://github.com/jthakur93/skill-maestro.git
cp -r skill-maestro/skill-maestro ~/.claude/skills/
```

## Use

It triggers on its own for multi-step deliverables: reels, campaigns, landing pages, proposals, decks, data analyses, CV tailoring, research and app features.

To force it, say **"max mode"**, **"use the best skills"** or **"route this"**. To see the plan without running it, ask **"which skills would this need?"**

## What's inside

```
skill-maestro/
├── SKILL.md                  # the workflow
├── references/
│   ├── stage-maps.md         # expert stage chains for 17 deliverable types
│   └── rubrics.md            # default quality checklists for each type
└── evals/                    # 12 test cases with 35 checks
```

## Testing

Built through three rounds of testing with Anthropic's skill-creator process, on 12 test cases: a real 319-skill library, a built-ins-only library, quick questions, follow-up edits, unconnected plugins, launches with several deliverables, clashing skill rules and niche domains. Pass rate went from 64% to 100% of 35 checks. The checks were graded by the model that wrote the skill, so independent test runs are welcome. If you have Claude Code, run `cd skill-maestro && claude plugin eval .`. Two cases (the funnel CSV and the NDA) need you to add their input files to a `files/` folder first.

## Contributing

Found a task where Maestro picked the wrong skill? Open an issue with the prompt and the skills you have installed. Those reports are the fastest way to improve it.

## License

MIT © Jyoti Thakur
