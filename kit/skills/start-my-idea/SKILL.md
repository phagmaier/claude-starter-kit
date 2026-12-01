---
name: start-my-idea
description: Turn a new website or app idea into a project folder, a plan, and a chosen visual design, through a friendly interview. Use when the user has a new idea, wants to start a new project, or wants to plan a big new part of an existing one.
license: Complete terms in LICENSE
---

# Start My Idea

The user is not a developer (see their global CLAUDE.md). Turn their idea into a plan that later sessions build from, without them needing to understand the plan's technical side. By the end they have a project folder, a design they picked, a plan they agreed to, and a GitHub backup.

## 1. Set up the project folder

If the current folder already holds a project (it has `AGENTS.md`), plan the new part inside it and skip to step 2.

Otherwise ask for a short name for the project, suggesting one from what they've said. Create `Claude Projects\<name>` in their user folder (kebab-case), work inside it from now on, and run `git init` there.

## 2. Interview

Interview them with [grilling](../grilling/SKILL.md), adapted for someone who knows their business but not software:

- Ask two or three questions at a time, about the business, the customers, what visitors should be able to do, and the feel they want. Never ask about frameworks, databases, or hosting; decide those yourself using the defaults in their global CLAUDE.md.
- Use examples from their business. "When a customer books a class, should they get a confirmation email?" works better than "What notifications do you need?"
- Suggest things they may not have thought of, such as what a visitor sees on a phone, how they get in touch, or what happens when something is sold out, and recommend an answer for each.
- Keep the first version small. Offer to put nice-to-haves on a "later" list so the first version is ready sooner.
- Flag anything that costs money, like hosting beyond free tiers, paid services, or domain names, and anything involving payments or personal customer data. Explain the trade-off in plain words.

Record decisions as they settle with [domain-modeling](../domain-modeling/SKILL.md), using the layout in [PROJECT-DOCS.md](../domain-modeling/PROJECT-DOCS.md). Don't ask permission for each save.

## 3. Pick a look

When the project has pages people will see, build three distinctly different designs with [prototype](../prototype/SKILL.md), filled with their real business content, and open them in the preview. Tell them how to switch between designs with the arrows at the bottom. Ask which they like, or which parts of each, then refine the winner until they're happy. Keep the chosen design in `docs/prototypes/`.

## 4. Write the plan

1. Write `docs/SPEC.md` with [to-spec](../to-spec/SKILL.md).
2. Write `docs/TASKS.md` with [to-tasks](../to-tasks/SKILL.md). The first task sets up the app with a `.claude/launch.json` preview configuration, so the desktop app can open it in the preview.
3. Write `AGENTS.md` as PROJECT-DOCS.md describes, and a `CLAUDE.md` containing `@AGENTS.md`. Start `AGENTS.md` with a short "Who you're working with" section, because some sessions, such as cloud sessions, don't load the user's global instructions. Say that the owner is a non-technical business owner who works only in the Claude desktop app, and that agents must:
   - talk in plain, everyday language and keep messages short and clear
   - ask about the business and design, never about technical choices
   - run every command themselves and never ask the owner to use a terminal or edit files
   - show visible changes in the preview, and confirm before anything that costs money, publishes, or deletes

Then give them the plan in plain words, not the documents themselves: what the first version will do, what's on the "later" list, and the milestones in order, each in one line. Ask if anything is missing or wrong, and update the spec and tasks to match their answer.

## 5. Back it up

Commit everything. If the GitHub CLI is signed in, create a private repository with `gh repo create <name> --private --source . --push`. If it isn't, tell them their work is saved on this computer and that GitHub backup can be set up later.

## 6. Tell them what's next

Tell them in two or three lines:

- Next time they open the Code tab, choose the folder `Claude Projects\<name>` in their user folder.
- Type `/build-next` to build the first piece. They can keep typing it until the plan is done.
