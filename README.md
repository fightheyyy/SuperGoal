<p align="center">
  <img src="./docs/supergoal-icon.png" width="96" alt="SuperGoal icon">
</p>

<div align="center">

# SuperGoal

### Acceptance-first orchestration for Codex goal mode

**Coding agents need a definition of done.**

[中文 README](./README.zh-CN.md) · [Demo](#demo) · [Why](#why) · [Core Loop](#core-loop) · [Download](#download) · [Skills](#install-the-skills)

</div>

---

> What if every messy coding request became a bounded goal contract before Codex started editing files?

SuperGoal is a Codex goal-mode workflow kit: a macOS menu-bar app plus two local Codex skills.

Coding agents do not only fail because they write bad code. They fail because nobody defined what "done" means before the work started.

It is not a prompt lengthener. It turns rough, emotional, example-heavy, or ambiguous requests into acceptance-first goal contracts: objective, scope, non-goals, stop conditions, child subagent goals, SuperDev architecture gate, and final verification.

The result is not just a prettier prompt. The result is a coding agent that knows:

- what outcome it must prove,
- what work is out of scope,
- when to dispatch subagents,
- when to stop,
- and what evidence is required before saying "done".

---

## Demo

![SuperGoal promo preview](./docs/supergoal-promo.gif)

[Watch the full MP4 demo](https://github.com/fightheyyy/SuperGoal/releases/download/v0.1.2/SuperGoal-promo.mp4)

---

## Why

Goal mode is powerful, but broad repository work fails when the agent treats the user's raw request as the plan. SuperGoal makes the parent Codex agent become the dispatcher and acceptor before it becomes the implementer.

| Failure mode | SuperGoal answer |
|---|---|
| The request is vague, emotional, or full of examples | Convert it into observable acceptance and stop metrics |
| The agent starts implementing before scope is bounded | Require a parent Goal Contract before production edits |
| Long work becomes one giant agent thread | Dispatch bounded child Goal Contracts to subagents |
| Subagents return opinions without lifecycle proof | Require child goal create/complete/blocked evidence |
| "Done" means the agent changed files | Require final parent verification before closeout |
| Architecture drifts during implementation | Pair with SuperDev's `SPEC.md` / `PLAN.md` gate |

---

## Core Loop

```text
rough request
  -> acceptance / stop metrics
  -> parent Goal Contract
  -> subagent opportunity scan
  -> bounded child Goal Contracts
  -> SuperDev architecture gate
  -> implementation / integration
  -> final verification
  -> complete or blocked
```

SuperGoal is built around three ideas:

1. **Acceptance first**: start from what must be true when the work stops, not from a list of implementation guesses.
2. **Parent-agent ownership**: the main Codex agent owns scope, dispatch, merge decisions, final verification, and completion.
3. **Bounded child goals**: subagents receive explicit child contracts with allowed scope, forbidden work, stop metrics, expected output, and lifecycle requirements.

---

## What Is Included

- `plugin/supergoal.app-src`: a macOS menu-bar app that rewrites selected text in Codex into a structured goal prompt.
- `skills/supergoal`: a Codex skill for shaping broad requests into bounded parent / child goal contracts.
- `skills/superdev`: a Codex skill for spec / plan-guided repository implementation.

SuperGoal is the goal compiler and orchestrator. SuperDev is the architecture gate. They are designed to be used together:

```text
Use $supergoal and $superdev.
```

---

## macOS App

The app sits in the menu bar as a small monochrome keyboard icon.

In Codex:

1. Type a rough request in the input box.
2. Select the text.
3. Press the SuperGoal shortcut.
4. Wait for the small keyboard animation.
5. The selected text is replaced with a clearer goal-mode prompt.
6. Send it to Codex.

Features:

- In-place replacement inside the Codex input box.
- Default shortcut: `Control + Option + Command + G`.
- Custom shortcut from the menu bar settings.
- API key, Base URL, and model configuration.
- Custom compiler prompt for personal development habits.
- OpenAI-compatible gateways via configurable Base URL.
- Built-in fallback prompt using `$supergoal` and `$superdev` when no custom prompt is set.

---

## Download

Download the latest macOS package from:

[GitHub Releases](https://github.com/fightheyyy/SuperGoal/releases/latest)

Use the `.dmg` file, for example:

```text
SuperGoal-v0.1.2.dmg
```

Open the disk image, drag `supergoal.app` to `Applications`, then launch it.

The app is ad-hoc signed but not notarized. macOS may ask you to confirm opening it in Privacy & Security.

---

## Setup

1. Open `supergoal.app`.
2. Click the menu-bar keyboard icon.
3. Open `Settings...`.
4. Configure:
   - API key
   - Base URL
   - model
   - shortcut
5. Optional: open `Custom Compiler Prompt...` and write your own prompt optimizer instruction.

Base URL examples:

```text
https://api.openai.com
https://api.openai.com/v1
https://api.openai.com/v1/responses
https://your-gateway.example.com/v1
https://your-gateway.example.com/v1/chat/completions
https://your-gateway.example.com/v1/responses
```

If the Base URL is a root or `/v1` URL, SuperGoal tries OpenAI-compatible chat completions first, then falls back to responses.

---

## Custom Compiler Prompt

The built-in compiler prompt is designed for Codex goal mode and defaults to using:

```text
$supergoal
$superdev
```

If you leave the custom compiler prompt empty, SuperGoal uses that built-in behavior.

If you fill in a custom compiler prompt, SuperGoal uses your prompt instead. This is useful if you have your own development style, preferred constraints, testing habits, or prompt structure.

---

## Install The Skills

Clone this repository and copy the skills into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills
cp -R skills/supergoal ~/.codex/skills/
cp -R skills/superdev ~/.codex/skills/
```

Then you can mention them in Codex:

```text
Use $supergoal and $superdev.
```

---

## Build From Source

Requirements:

- macOS
- Xcode Command Line Tools
- Swift compiler

Build:

```bash
cd plugin/supergoal.app-src
./build.sh
```

Install locally:

```bash
./install.sh
open /Applications/supergoal.app
```

Build a release disk image:

```bash
./package_dmg.sh
```

The `.dmg` is written to:

```text
plugin/supergoal.app-src/release/
```

---

## Security Notes

- No API key is bundled in this repository.
- API keys are stored locally in the macOS keychain.
- Base URL, model, shortcut, and custom prompt are stored locally.
- Selected text is sent only to the Base URL you configure.
- Do not commit real API keys or private project data.

---

## License

MIT. See [LICENSE](./LICENSE).
