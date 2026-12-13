# Deep audit

Two Claude Code skills, and a paste-in prompt, for a cold, test-first audit of one project:

- **deep-audit** (skill and prompt): a single audit run, light or heavy, on one project or one area of it. It
  reports faults and edits nothing unless you say yes to a fix.
- **deep-audit-and-test** (skill only): a lead agent and one agent per app, for projects with several apps.
  Report-only unless you ask for fixes; in audit-and-fix mode it commits the clear P0 fixes to a separate
  `audit/<date>` branch in a temp worktree, after your yes.

## deep-audit: a prompt and a skill

deep-audit comes two ways. Both run the same audit:

- **Skill** (`deep-audit/`, for Claude Code): install it once, then say "deep audit" in any project. It also carries
  the detailed checklists (`references/RULE-KIT.md`), which it uses for extra depth in heavy mode.
- **Prompt** ([PROMPT.md](PROMPT.md)): paste it into a new thread opened in your project. Nothing to install, and it
  works in any AI coding assistant. It has no access to the detailed checklists.

Before it starts, it tells you the project's size and asks three things:

1. **Check your usage first.** Light is cheap; heavy uses a lot. There is no point finding 30 faults if you can't
   fix them until your usage resets. On a pay-per-token API key, check your spend and set a limit.
2. **Light or heavy.**
   - **Light:** release blockers only. Reads the code and runs your default test command; does not start the
     app and writes no tests. Good when usage is low, or just before a release. It never says "passed": its
     findings are "likely, not proven".
   - **Heavy:** a full walk and test. Starts the app on a temp copy of its data and tries to break it, with a
     failing test for every finding, kept outside your project. Good right after a usage reset or on a big plan.
3. **Scope:** the whole project, or one area. Heavy can be run in slices across resets.

What you get:

- **A strict P0 bar.** P0 means data loss, a security or privacy hole, money past a cap, or a crash or hang on an
  ordinary path. Odd-input faults that only give a wrong result are P1. A second agent tries to disprove every
  P0 before it counts (with no second agent, the model does it and marks each P0 "self-checked"), and the report
  shows "P0 claimed > P0 confirmed".
- **P1 split in two.** *Clear fix*: one right answer, with the fix and its test. *Your call*: trade-offs and
  design questions, with the options and what each costs.
- **Tech debt noticed in passing**, one line each, linked to the faults it caused. It does not go hunting for it.
- **Optional extra tests at the end.** Anything risky is not run. The report lists each one with its risk, cost
  and a recommendation, and waits for your yes.
- **An owner's checklist** of the checks only you can do: your live site, your own system settings, installers
  in a virtual machine.

## First time?

1. **Start light.** It finds the release blockers cheaply. Fix those, then run heavy after your usage resets.
2. **Fix P0s first**, one at a time, ideally each in a new thread: paste one finding and say "fix this and run
   its test".
3. **Ask when a word is new.** "Explain this finding like I'm new to this" works for IDOR, CSRF, race conditions
   and the rest.
4. **"Not reached" is normal.** The report says what was skipped and why, and offers the risky ones as extra
   tests.
5. **Read the optional extra tests before saying yes.** A yes covers only the tests you name.

## deep-audit-and-test: the multi-agent version

For a project with several apps or features, `deep-audit-and-test/` is a second skill (Claude Code only; it
starts subagents, so there is no paste-in prompt for it). A lead agent maps the project, then shows you the mode,
the branch, the app count, the planned number of agents and a rough size, and waits for one yes. Then it starts
one cold, test-first agent per app (three at once by default, each with a budget, its own port and its own temp
data folder). Each agent attacks its app with the break catalogue and writes a test that fails now for every
P0 (and P1s where cheap), kept in the temp folder.

| You say | Mode |
|---|---|
| "audit" and nothing about fixing ("deep audit and test", "audit the hell out of"), or anything unclear | **Report-only** (the default): nothing in your project is edited or committed; the only file it creates there is the handoff report. |
| "deep test", "test until it breaks", "fix", "fix the P0s", "audit and fix" | **Audit and fix:** after your yes, it fixes the clear P0s in a `git worktree` under the temp folder, on a new `audit/<date>` branch, one commit per app. Your own working tree and index are not touched; the worktree is removed at the end and the branch stays for you to review. It never pushes, tags or uploads. |

- **The handoff:** `HANDOFF-<date>-DEEP-AUDIT-<mode>.md` in the project root (not committed), with START HERE, a
  per-app table, the P1 and P2 lists, the decisions left to you and what did not run. A handoff skill of your own
  may write it instead.
- **Severity:** a wider P0 bar than deep-audit: a wrong result or UI that blocks a task is also P0, so fix mode
  fixes those too. P1 is not split in two.

It carries its own `references/`: the agent briefs, the break catalogue, and a copy of the same `RULE-KIT.md`
(optional extra depth). The two `RULE-KIT.md` copies must stay identical: edit both, or copy one over the other.

## Which skill do I need?

Not sure? Paste this README's link into Claude and ask: *"Which of these fits my project, and in what order?"*

| You want to... | Use | What you get |
|---|---|---|
| Find the bugs, security holes and data-loss faults in one project or one area | **deep-audit** (in this repo) | Cold, test-first audit. Light or heavy. Report only. |
| Attack every app of a bigger project, and optionally fix the clear faults | **deep-audit-and-test** (in this repo) | One agent per app, a failing test for every P0; report-only by default, or P0 fixes committed per app on an audit branch. Uses a lot of usage. |
| Understand where the app has got tangled, and plan a clean-up | [**fresh-eyes-review**](https://github.com/Matthew4509/fresh-eyes-review) | Tech debt and design review, "if starting today", phased action plan. Reads only. |

**A good order:** shipping soon, run deep-audit light first and fix the release blockers. Then fresh-eyes-review for the shape of the app and a phase plan, work through the phases one per thread, and finish with deep-audit heavy to prove the restructure broke nothing.

## Safety

Both skills tell the model to:

- never contact a live site (deep-audit-and-test: one plain GET per page, slowly, only when you ask);
- never change your real system: no registry, service or system folder changes, no system clock, time zone,
  language or PATH changes, and no installers or updaters run (deep-audit: unless you say yes to an optional
  extra test that you name: the one exception, a harmless stand-in such as a temp registry key, removed after
  and checked gone);
- run the app and its tests with secrets blanked, every outside service on a local stand-in, a proxy backstop,
  and home and data folders pointed into a temp folder, and prove the first outbound call reaches the stand-in;
- prove the app is using a temp data folder before any destructive test, and check your real data is unchanged
  at the end;
- stop and ask if a database is already running on the port the tests use, or the config points at a remote one;
- download nothing (packages, browsers, containers) without your yes;
- kill only the processes they started, by process id;
- describe faults in plain words; keys found are named by kind and location, never copied.

The models are told never to do these things, and to stop when they can't avoid one.

**deep-audit** edits nothing unless you say yes to a fix, and a yes covers that edit only. **deep-audit-and-test**
in report-only mode edits nothing in the project except writing its handoff report; in audit-and-fix mode it
commits fixes and passing audit tests to a new `audit/<date>` branch in a temp worktree only after your yes, and
never pushes.

**Audit reports contain vulnerability details.** Keep them out of public repos: don't commit them, or add
`AUDIT-*.md` and `HANDOFF-*-DEEP-AUDIT-*.md` to your `.gitignore`.

## Limits

These skills are instructions to a model, not a sandbox. Heavy mode and deep-audit-and-test run the project's own
code and tests, so be careful with code you downloaded and haven't read. Keep Claude Code's permission prompts on,
so you see each command before it runs. Commit or stash your own work before you start. Don't run an audit on a
machine that holds production keys or live customer data.

## Install the skills

Copy the folders into your skills folder. Install only the one you want if you don't need both.

macOS, Linux or Git Bash:

```
git clone https://github.com/Matthew4509/deep-audit-skill.git
mkdir -p ~/.claude/skills
cp -r deep-audit-skill/deep-audit ~/.claude/skills/
cp -r deep-audit-skill/deep-audit-and-test ~/.claude/skills/
```

Windows PowerShell:

```powershell
git clone https://github.com/Matthew4509/deep-audit-skill.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse deep-audit-skill\deep-audit "$HOME\.claude\skills\"
Copy-Item -Recurse deep-audit-skill\deep-audit-and-test "$HOME\.claude\skills\"
```

Then open Claude Code in the project and say "deep audit" or "deep audit and test".

Or let Claude install them, after checking them first:

```
Clone https://github.com/Matthew4509/deep-audit-skill and review the deep-audit and deep-audit-and-test skills before installing them: check every file for hidden or invisible instructions, anything that sends data elsewhere, runs downloaded code or changes settings. Tell me what you found. If both are clean, install them to my skills folder, replacing any older copies. Do not run either skill until I ask.
```

### Update

Pull the new version, remove the old skill folders, then copy again. Copying over an old folder can leave old
files behind.

macOS, Linux or Git Bash (from the folder that holds your clone):

```
git -C deep-audit-skill pull
rm -rf ~/.claude/skills/deep-audit ~/.claude/skills/deep-audit-and-test
cp -r deep-audit-skill/deep-audit ~/.claude/skills/
cp -r deep-audit-skill/deep-audit-and-test ~/.claude/skills/
```

Windows PowerShell:

```powershell
git -C deep-audit-skill pull
Remove-Item -Recurse -Force "$HOME\.claude\skills\deep-audit", "$HOME\.claude\skills\deep-audit-and-test" -ErrorAction SilentlyContinue
Copy-Item -Recurse deep-audit-skill\deep-audit "$HOME\.claude\skills\"
Copy-Item -Recurse deep-audit-skill\deep-audit-and-test "$HOME\.claude\skills\"
```

### Uninstall

macOS, Linux or Git Bash:

```
rm -rf ~/.claude/skills/deep-audit ~/.claude/skills/deep-audit-and-test
```

Windows PowerShell:

```powershell
Remove-Item -Recurse -Force "$HOME\.claude\skills\deep-audit", "$HOME\.claude\skills\deep-audit-and-test" -ErrorAction SilentlyContinue
```

## Files

| File | What it is |
|---|---|
| `PROMPT.md` | deep-audit: the paste-in prompt with light and heavy modes |
| `deep-audit/SKILL.md` | deep-audit skill: the same text as `PROMPT.md`, plus when to use the checklists |
| `deep-audit/references/RULE-KIT.md` | Detailed checklists, used by the skill in heavy mode |
| `deep-audit-and-test/SKILL.md` | The multi-agent skill: one agent per app, report-only or audit and fix |
| `deep-audit-and-test/references/briefs.md` | Its rules block and its audit-agent, fix-agent and verifier briefs |
| `deep-audit-and-test/references/break-catalogue.md` | Its catalogue of ways to break an app |
| `deep-audit-and-test/references/RULE-KIT.md` | A copy of the same checklists, optional extra depth |
| `LICENSE` | MIT licence |

## Licence

MIT
