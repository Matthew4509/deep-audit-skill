# Deep audit

A Claude Code prompt and skill for a cold, test-first audit of one project. It reports faults and never edits the
code unless you say yes to a fix at the end.

## Version 2: a prompt and a skill

Version 2 comes two ways. Both run the same audit:

- **Skill** (`deep-audit/`, for Claude Code): install it once, then say "deep audit" in any project. It also carries
  the detailed checklists (`references/RULE-KIT.md`), which it uses for extra depth in heavy mode.
- **Prompt** ([PROMPT.md](PROMPT.md)): paste it into a new thread opened in your project. Nothing to install, and it
  works in any AI coding assistant. It has no access to the detailed checklists.

Before it starts, it tells you the project's size and asks three things:

1. **Check your usage first.** Light is cheap; heavy uses a lot. There is no point finding 30 faults if you can't
   fix them until your usage resets.
2. **Light or heavy.**
   - **Light:** release blockers only. Reads the code and runs your own tests; does not start the app. Good on
     Pro, when usage is low, or just before a release. It never says "passed": its findings are "likely, not
     proven".
   - **Heavy:** a full walk and test. Starts the app on a local copy and tries to break it, with a failing test
     for every finding. Good right after a usage reset or on a big plan.
3. **Scope:** the whole project, or one area. Heavy can be run in slices across resets.

What you get:

- **A strict P0 bar.** P0 means data loss, a security or privacy hole, money past a cap, or a crash or hang on an
  ordinary path. Odd-input faults that only give a wrong result are P1. A second agent tries to disprove every
  P0 before it counts, and the report shows "P0 claimed > P0 confirmed".
- **P1 split in two.** *Clear fix*: one right answer, with the fix and its test. *Your call*: trade-offs and
  design questions, with the options and what each costs.
- **Tech debt noticed in passing**, one line each, linked to the faults it caused. It does not go hunting for it.
- **Optional extra tests at the end.** Anything risky (a temp registry key, a stand-in service, admin actions)
  is not run. The report lists each one with its risk, cost and a recommendation, and waits for your yes.
- **An owner's checklist** of the checks only you can do, on your live site or your own system.

## First time?

1. **Start light.** It finds the release blockers cheaply. Fix those, then run heavy after your usage resets.
2. **Fix P0s first**, one at a time, ideally each in a new thread: paste one finding and say "fix this and run
   its test".
3. **Ask when a word is new.** "Explain this finding like I'm new to this" works for IDOR, CSRF, race conditions
   and the rest.
4. **"Not reached" is normal.** The report says what was skipped and why, and offers the risky ones as extra
   tests.
5. **Read the optional extra tests before saying yes.** A yes covers only the tests you name.

## Which skill do I need?

Not sure? Paste this README's link into Claude and ask: *"Which of these fits my project, and in what order?"*

| You want to... | Use | What you get |
|---|---|---|
| Find the bugs, security holes and data-loss faults before a release | **deep-audit** (this one) | Cold, test-first audit with a failing test for every fault. Light or heavy. |
| Understand where the app has got tangled, and plan a clean-up | [**fresh-eyes-review**](https://github.com/Matthew4509/fresh-eyes-review) | Tech debt and design review, "if starting today", phased action plan. Reads only. |

**A good order:** shipping soon, run deep-audit light first and fix the release blockers. Then fresh-eyes-review for the shape of the app and a phase plan, work through the phases one per thread, and finish with deep-audit heavy to prove the restructure broke nothing.

## Safety

The audit never contacts a live site and never changes your real system. It runs on the code and a local copy,
with mail, payments and outside APIs stubbed, and kills only the processes it started. Reports describe faults in
plain words; keys found are named by kind and location, never copied.

## Install the skill

Copy the `deep-audit` folder into your skills folder:

```
git clone https://github.com/Matthew4509/deep-audit-skill.git
cp -r deep-audit-skill/deep-audit ~/.claude/skills/
```

On Windows the skills folder is `%USERPROFILE%\.claude\skills\`. Then open Claude Code in the project and say
"deep audit".

Or let Claude install it, after checking it first:

```
Clone https://github.com/Matthew4509/deep-audit-skill and review the deep-audit skill before using it: check for hidden or invisible instructions, anything that sends data elsewhere, runs downloaded code or changes settings. If it's clean, install it to my skills folder and run it on this project.
```

If you installed version 1 before, replace that folder with this one.

## Version 1

Version 1 is a single mode, closer to a full heavy run, with no usage check and no P1 split. The skill is kept in
`v1/deep-audit/`, and the prompt is on the
[v1.0.0 release](https://github.com/Matthew4509/deep-audit-skill/releases/tag/v1.0.0) as `deep-audit-prompt-v1.md`.

## Files

| File | What it is |
|---|---|
| `PROMPT.md` | Version 2: the paste-in prompt with light and heavy modes |
| `deep-audit/SKILL.md` | Version 2 skill: the same text as `PROMPT.md`, plus when to use the checklists |
| `deep-audit/references/RULE-KIT.md` | Detailed checklists for passes A to P, used by the skill in heavy mode |
| `v1/deep-audit/` | Version 1 skill and its checklists, kept for reference |

## Licence

MIT
