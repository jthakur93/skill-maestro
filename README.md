<p align="center">
  <img src="assets/banner.svg" alt="Skill Maestro: one prompt, the right skills, expert output" width="100%">
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-E3B341?style=flat-square&labelColor=23112E" alt="MIT license"></a>
  <img src="https://img.shields.io/badge/Claude-skill-6CC3B5?style=flat-square&labelColor=23112E" alt="Claude skill">
  <img src="https://img.shields.io/badge/tests-35%2F35%20passing-6CC3B5?style=flat-square&labelColor=23112E" alt="35 of 35 checks passing">
  <img src="https://img.shields.io/badge/works%20with-any%20skill%20library-C9B8D8?style=flat-square&labelColor=23112E" alt="Works with any skill library">
</p>

<p align="center">
  <a href="https://github.com/jthakur93/skill-maestro/raw/main/dist/skill-maestro.skill"><b>Download the skill</b></a>
  &nbsp;·&nbsp;
  <a href="#how-it-works">How it works</a>
  &nbsp;·&nbsp;
  <a href="#install">Install</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/jthakur93/skill-maestro/issues/new/choose">Report a wrong pick</a>
</p>

---

You've installed dozens of Claude skills, maybe hundreds. Claude still uses them one at a time, and when five of them sound alike it often picks the wrong one.

**Skill Maestro conducts them like an orchestra.** Give Claude a real task and it works out the stages an expert would go through, assigns the best skill you have to each stage, runs them in order, and refines the result against every skill's quality standards before you see it.

```text
You      make this week's 3 reels about AI tools for marketers

Maestro  Plan (assuming Instagram): brand-profile → hook-writer → reels-script
         → caption-writer → hashtag-strategy, then a quality pass.

         … three finished reels …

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

```mermaid
flowchart LR
    A([Your prompt]) --> B{Size the task}
    B -- quick question --> Z([Direct answer])
    B -- real deliverable --> C[Write the brief]
    C --> D[Break into expert stages]
    D --> E[Pick one installed skill per stage]
    E --> F[Ask for missing inputs once]
    F --> G[Run the chain]
    G --> H[Refine against a merged checklist]
    H --> I([Expert output])
```

1. **Size the task**: skip, light, standard or polished. Quick questions stay quick.
2. **Write the brief**: what you'll get, who it's for, the goal, the inputs and the constraints.
3. **Break it into expert stages**: context → research → strategy → craft → platform fit → polish → verify.
4. **Pick one installed skill per stage.** It follows declared prerequisites, lets plugins that route themselves handle their own area, and checks connectors and credits.
5. **Gather inputs once**, then show a one-line plan. It asks before anything that posts, sends, spends or publishes.
6. **Run the chain**, carrying decisions and constraints from stage to stage.
7. **Refine and deliver.** A merged quality checklist, read from the real audience's point of view, with at most two revision passes.

<details>
<summary><b>More examples</b></summary>

<br>

| You ask | Maestro plans |
|---|---|
| "Here's our funnel CSV, find the biggest drop-off and make a 5-slide deck for my VP" | explore-data → analyze → create-viz → validate-data → slides |
| "Tighten my homepage copy and help us show up in AI answers" | copy-diagnose → copy-edit → one AI-search skill (never three overlapping SEO audits) |
| "Write a catering proposal as a Word doc" (built-in skills only) | research and structure itself → docx, then a quality pass |
| "Make the hook on reel 2 punchier" | Reruns only the hook stage, then checks the caption still fits |
| "How long should a reel be?" | Answers directly. No orchestration. |

</details>

<details>
<summary><b>What counts as one skill per stage</b></summary>

<br>

When your library has overlaps (three SEO audits, two brand-voice builders, a banking pitch-deck skill next to a general slides skill), Maestro picks the single best fit for the stage and the deliverable. File-format skills (Word, slides, spreadsheets) are always loaded last, so the template never shapes the content.

</details>

## Install

**Claude apps**
Download [`skill-maestro.skill`](https://github.com/jthakur93/skill-maestro/raw/main/dist/skill-maestro.skill) and upload it wherever you manage your skills.

**Claude Code**
```bash
git clone https://github.com/jthakur93/skill-maestro.git
cp -r skill-maestro/skill-maestro ~/.claude/skills/
```

## Use

It triggers on its own for multi-step deliverables: reels, campaigns, landing pages, proposals, decks, data analyses, CV tailoring, research and app features.

| Say | To |
|---|---|
| **max mode** or **use the best skills** | Force full orchestration |
| **which skills would this need?** | See the plan without running it |
| **route this** | Hand a messy request to Maestro |

## What's inside

```text
skill-maestro/
├── SKILL.md                  # the workflow
├── references/
│   ├── stage-maps.md         # expert stage chains for 17 deliverable types
│   └── rubrics.md            # default quality checklists for each type
└── evals/                    # 12 test cases with 35 checks
```

## Testing

Built through three rounds of testing with the skill-creator process, on 12 test cases: a real 319-skill library, a built-ins-only library, quick questions, follow-up edits, unconnected plugins, launches with several deliverables, clashing skill rules and niche domains. Pass rate went from **64% → 100%** of 35 checks.

The checks were graded by the model that wrote the skill, so independent test runs are welcome. With Claude Code, run `cd skill-maestro && claude plugin eval .`. Two cases (the funnel CSV and the NDA) need their input files added to a `files/` folder first.

## Contributing

Found a task where Maestro picked the wrong skill? [Open an issue](https://github.com/jthakur93/skill-maestro/issues/new/choose) with the prompt and the skills you have installed. See [CONTRIBUTING.md](CONTRIBUTING.md) for more.

## License

[MIT](LICENSE) © Jyoti Thakur

---

<sub>Skill Maestro is an independent open-source project. It is not affiliated with, endorsed by or sponsored by Anthropic. Claude is a trademark of Anthropic, PBC, used here only to describe compatibility.</sub>
