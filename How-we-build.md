# How we build Literaki Lounge

*This page is in English only.*

We build Literaki Lounge with AI coding agents. A person decides what to build and approves what ships; the
agents write most of the code. This page says which tool does which part of the work, and how the
work is organised.

## Who does what

| Work | Tool | Model |
|---|---|---|
| Most of the code | [Claude Code](https://claude.com/claude-code) | most often Opus |
| Research and design | Claude Code | most often Fable or Opus |
| Research and design | Codex | Astra |
| Research and design | ChatGPT, used directly | Astra |
| Some of the helper tools | Codex | Astra and Sol |

The human side decides what to build, answers the product questions, plays the game on real devices
and approves what ships. The agents do the reading, the writing, the testing and the measuring.

## The harness: maister

Almost all work in Claude Code runs through **[maister](https://github.com/SkillPanel/maister)** — a
plugin (MIT licence) that gives Claude Code structured workflows and makes it follow the project's
own written standards.

An agent remembers nothing between sessions. With maister, every task starts by reading the
project's standards and ends by checking the work against them.

To install it in Claude Code:

```
/plugin marketplace add SkillPanel/maister
/plugin install maister@maister-plugins
```

## How we use maister

### 1. Once: set the project up

```
/maister:init
```

Scans the codebase and writes the project's documentation and standards. Done once, at the start.

### 2. Whenever we learn something: update the standards

```
/maister:standards-update
```

Adds or changes a standard — a convention we agreed on, or a mistake we do not want to repeat. This
is how a lesson from one task reaches every later task.

### 3. The workflows

| Command | Use it for | What it does |
|---|---|---|
| `/maister:research` | A question that must be answered before a decision. | Gathers evidence from the code, the docs and the web, compares the options and writes a report. Builds nothing. |
| `/maister:development` | A full feature or a larger fix. | Runs the whole road: requirements → specification → plan → implementation → verification, pausing for approval between phases. |
| `/maister:quick-plan` | A smaller task where we want to see the plan first. | Explores the code and writes a plan that names the standards it must meet. Code is written only after the plan is approved. |
| `/maister:quick-dev` | A small task with a clear answer. | Implements it straight away, with the standards applied and checked. |

Most day-to-day changes are `quick-dev` or `quick-plan`. Larger pieces go through `research` first
and `development` after.

## How a change moves

1. **An issue** says what should change and why.
2. **A branch of its own.** Work never happens on the main branch.
3. **Tests come with the change.** Where a test guards a rule, we break the code on purpose and
   check that the test goes red — a test that cannot fail guards nothing.
4. **A pull request**, and CI runs the whole suite.
5. **Merge on green, then deploy.**
6. **Decisions are written down.** Anything not obvious gets a short decision record, so the next
   agent — or person — can read why the code is the way it is.

## How big it is

*Measured on 2026-10-28 with the project's own line counter. The project grows every day, so these
figures are a snapshot.*

**Code**, in lines, not counting blank lines and comments:

| Part | Code | Tests |
|---|---:|---:|
| Server (Go) | 179,000 | 328,000 |
| Web client (TypeScript, Svelte) | 86,000 | 151,000 |
| Android client (Kotlin) | 21,000 | 19,000 |
| Helper tools (Python): the dictionary builder, the table photos | 20,000 | 14,500 |
| **Total** | **306,000** | **512,000** |

About 3,000 files. There are more lines of tests than of code.

**Documentation**, in words of prose:

| Kind | Documents | Words |
|---|---:|---:|
| Decision records | 700 | 1.5 million |
| Standards | 300 | 1.0 million |
| Specifications, plans and research, one set per task | 4,000 | 9.0 million |
| Everything else: vision, READMEs, tool docs, this wiki | 160 | 0.3 million |
| **Total** | **5,160** | **11.8 million** |

For scale: The Lord of the Rings, all three volumes, is about half a million words, and **all** of
Agatha Christie's books together come to between 5 and 6 million.

## Why so much is written down

The standards, the decision records and the tests are the project's memory. An agent starting a new
session knows only what it can read, so what is not written down is lost. Writing it down is what
lets many short sessions build one coherent application.

The source code lives in a private repository; this page is the public account of how it is written.
