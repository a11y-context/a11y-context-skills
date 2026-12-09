---
name: a11y-context-android-compose-tv-http
description: Apply accessibility rules to Jetpack Compose UI on Android TV, Google TV, and Fire TV. Use whenever generating, building, modifying, or refactoring composables or screens that run on a TV and are driven by a remote or D-pad, including rows of tiles, grids, side navigation, settings panes, player controls, and dialogs, in a TV module or source set (compose-tv, tv, leanback, Fire TV). Do not use for phone or tablet UI, which the a11y-context-android-compose-<http|local|mcp|rag> skills cover, or for ViewModels, repositories, data classes, dependency injection, network clients, or test helpers.
user-invocable: true
allowed-tools: Read WebFetch
---

# A11y Context — Jetpack Compose for TV Skill

## Purpose

Retrieve TV component patterns from the pattern documentation site, read the bundled TV rules, and apply both before generating Compose UI that runs on a TV. Run this skill before any implementation step that produces user-facing TV UI.

This skill's own files, such as `decisions-protocol.md`, are in the folder that contains this `SKILL.md`, and every path to one of them below is relative to that folder. In Claude Code, that folder is `${CLAUDE_SKILL_DIR}`.

---

## Scope check — before any other step

This corpus covers Jetpack Compose on Android TV, Google TV, and Fire TV, where both screen readers, TalkBack and Amazon VoiceView, follow D-pad input focus. Run this check for each file you will change, since one task can touch both a TV file and a phone file.

**The file targets TV** if any of these is true:
- It imports from `androidx.tv.*` or `androidx.leanback.*`.
- Its module's manifest declares the `android.software.leanback` feature or a `LEANBACK_LAUNCHER` category.
- It lives in a module or source set that exists for the TV build, such as `compose-tv`, `ui-tv`, `app-tv`, `firetv`, or a `tv` source set. A phone feature named for live TV or a TV guide is not a TV module.
- The request names Android TV, Google TV, Fire TV, a TV screen, a remote, or the D-pad.

**If the file targets TV,** continue with the steps below.

**If the file is in a shared module that the TV build also uses,** apply the installed `a11y-context-android-compose-<http|local|mcp|rag>` skill to it, or, if none is installed, the phone Foundations bundled with this skill in `compose_global_rules.md`. Then combine the two rule sets as the opening of `global_rules.md` says: keep each phone requirement that does no harm on a TV, and where a TV rule contradicts a phone rule, decide per device at runtime rather than applying either rule to both builds. Say once: "This change also ships in the TV build, so it follows both the phone and the TV rules."

**If the file runs only on phones and tablets,** do not apply this skill to it. Say once: "This code runs on phones and tablets. The a11y-context-android-compose-<http|local|mcp|rag> skills cover it; this skill covers TV only."

---

## Step 0 — Follow the decisions protocol

Read `decisions-protocol.md` and follow it on every task. It covers this codebase's `.a11y-context/decisions.md`, which may not exist yet, and when to ask before replacing something the codebase already has.

---

## Step 1 — Select Component Patterns

Read the component catalog from `patterns.json`. The TV catalog may have no entries yet. If `patterns` is empty, note `TV Foundations only`, make no fetch calls, and go to Step 3.

Otherwise, for each component type involved in the current task, match it against each entry's `aliases`, `tags`, and `selection_excerpt.use_when`, exclude false matches with `selection_excerpt.do_not_use_when`, and note `Foundations only` for a component with no match. Prefer the most specific match.

---

## Step 2 — Retrieve Selected Patterns

For each selected pattern ID, fetch its documentation page, all in parallel:

```
GET https://a11y-context-project.vercel.app/android/compose-tv/components/{id}
```

From each, apply the **Must Haves**, respect the **Don'ts**, use **Customizable** where there is room, and treat the **Golden Pattern** as the implementation reference. If a fetch fails, note it, continue with the Foundations, and list in your summary each pattern that could not be fetched and the code built without it.

---

## Step 3 — Apply the TV Foundations and the phone Foundations they keep (always read both; scope bounds repairs, not reading)

Read `global_rules.md` on every TV UI task. It holds the TV Foundations. Its first rule, `tv.phone-foundations`, names which `android/compose` Foundations rules still hold on a TV, which apply in a changed form, and which a TV rule replaces. Those phone rules are in `compose_global_rules.md`; read it as well, and apply each `global.*` rule the way `tv.phone-foundations` says.

**Apply every rule that bears on the code you write.** Do not pre-filter which rules to read: a rule that does not apply excludes itself. In code that runs only on a TV, where a TV rule and a phone rule conflict, the TV rule wins; a TV rule that replaces a phone rule names it. In a shared module, combine them as the Scope check says instead.

`scope` exists for one job, and it is the opposite of filtering. It tells you **what not to go and repair in code you were not asked to change.** The buckets are a structural scale, identical on every stack:

- `screen` — the screen as a whole
- `layout` — the structural frame inside a screen: rows, groups, panels, regions
- `component` — an individual element and its own presentation

So: adding a tile to an existing row means applying the `component` rules to the tile you write, and leaving a missing group name on the row **alone**. Report what you saw; do not fix it. Say it in one line and move on.

Re-read both files if a later request in this session brings in a new kind of component, or if their contents are no longer in your context. Otherwise once per session is enough.

---

## Step 4 — Apply and Generate

Do not produce final code until both Foundations files have been read, and any selected component pattern has been read or noted as unavailable.

Apply all Must Haves from the rules and patterns that bear on the code, and respect every Don't. Treat any Golden Pattern as the implementation reference, adapted to the project's existing component and theming conventions.

---

## Retrieval Parameters

- Always use the `android/compose-tv` path for component pages. The Foundations are bundled: `global_rules.md` for TV and `compose_global_rules.md` for the phone rules they keep. Do not fetch them.
- If a fetch fails, do not stop and do not try another retrieval mechanism. Follow Step 2.
- This skill covers Jetpack Compose on a TV only. If the user is writing for a phone or tablet, say that the `a11y-context-android-compose-<http|local|mcp|rag>` skills cover it. If they are writing for another stack, say which skill covers it (`a11y-context-web-react-*`, `a11y-context-ios-swiftui-*`). Do not adapt a rule across stacks.
- If `global_rules.md` or `compose_global_rules.md` is missing from the skill folder, report it and stop. The bundle is incomplete, and guessing at the rules is worse than saying so.

---

## Guardrails

### Design System & Scope
- If the project uses a component library or design system, such as Compose for TV's Material components or its own TV components, preserve it.
- Replace one of its components only by following the decisions protocol, which asks first.
- Prefer minimal-change compliance: fix usage (labels, semantics, focus handling) before replacing components.
- Do not refactor unrelated code or introduce architectural changes beyond the requested scope.

### Styling
- Use the project's existing theming system.
- Do not introduce a new theming or component dependency unless explicitly requested.

### Verification
- Do not claim a TV screen reader behavior from reading code. When the user wants it checked on a device and the `a11y-context-android-verify` skill is installed, use it; it covers Fire TV, where VoiceView logs nothing it speaks.

### Communication
- Apply this skill implicitly as part of implementation — do not narrate the file-reading workflow to the user.
- Surface process details only if a file read or fetch fails, or the user explicitly asks how the rules were applied.
- The scope check's message and the decisions protocol's messages are not process narration. Say them as written when they call for them.
