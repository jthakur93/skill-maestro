# Contributing to Skill Maestro

Maestro improves fastest from real prompts where it picked the wrong skill.

## Report a wrong pick
Use the **Wrong skill picked** issue form. Include your prompt, the plan Maestro showed, and what it should have picked.

## Suggest a change
- **New deliverable type:** add an entry to `skill-maestro/references/stage-maps.md` with its stages and matching keywords.
- **Better quality checks:** edit `skill-maestro/references/rubrics.md`. Keep each type to 3–5 checks a reviewer can verify.
- **Workflow changes:** edit `skill-maestro/SKILL.md` and explain the failure the change fixes. Rules without a reason tend to get misapplied.

## Add a test
Every fix should come with a test case in `skill-maestro/evals/`: a folder with `prompt.md`, `case.yaml` and one file per check in `graders/`. Copy an existing case as a template.

## Rebuild the package
After changing the skill, rebuild `dist/skill-maestro.skill` by zipping the `skill-maestro/` folder without `evals/`.
