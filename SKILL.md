---
name: engine-not-game
description: Build any game or visual/client product as a data-driven engine plus an editor, never as one-off hardcoded content. Use for every game build, game feature, level/content addition, and any visual product where content will grow (sites, funnels, catalogs, dashboards). Content is data, never code. Includes editor-on-day-one, parallel lanes, scheduled jobs, simulation tests, admin triggers, performance budgets, and bot players. Source video credited in README.
---

# Engine, Not Game

Don't ask AI to make the game. Ask for a **data-driven engine** and an **editor** for that engine. Content is data, never code.

The failure this prevents: one-off hardcoded content (a specific rat, health 3, in a specific cellar). Every new creature/quest/item/page means more special-case code the AI must re-read and can break. The engine version has a generic creature system looping over data entries. Adding content = adding a data entry.

## The standing rule (write it into every project)

> Ideally, this should be a game engine running as little one-time quest/item code as possible.

Put it in the project rules file the AI reads every session (AGENTS.md / CLAUDE.md / project README), so every later job inherits it without re-explaining.

## The system, in order

### 1. Engine first, data-driven
Generic systems for every content type: creatures, items, quests, doors, trees, shops, hazards, levels, pages, offers. Each type gets a schema and data files (JSON/resources/tables) with properties. New content reuses the same code paths. Server/client split follows the same principle: shared generic logic, content as data.

Test: can a non-programmer add a new creature/item/page by editing data only? If not, the engine isn't done.

### 2. Rule in the project
The standing rule above, in the file every session reads. No exceptions without naming why.

### 3. Editor on day one
A visual editor over the same data: content panels, viewport, property fields per entity type. Human and AI use the **same editor UI**; the AI opens it in a browser and places/edits through it, so changes land in the same data files, never behind your back in code. Dragging a tree in the editor replaces prompt round-trips like "move the tree over there."

For client/visual products the editor is the admin/CMS panel over the same data the site renders from. If content can only change by editing code, there is no editor yet.

### 4. Lanes for parallel work
Parallel AI jobs each get their own lane (git worktree / partitioned file ownership) so they never collide in the same files. Scope jobs: content/data lanes vs engine lanes. Merge back through the gate. Data-driven content makes lanes naturally separable.

### 5. Scheduled jobs
Recurring/overnight AI runs pick up queued tasks: content through the data/editor, fixes, checks. Engine + editor + rules + tests are what make unattended work safe enough to compound. Every scheduled job needs a stop condition and a report.

### 6. Tests, including simulation tests
Automated tests cover engine behavior. Shared simulation/walking tests exercise systems the way gameplay does, so a data or engine change that breaks movement/combat/quests/rendering is caught before a lane merges. Unattended agents need a mechanical gate, not eyeballs.

### 7. Admin tool with trigger buttons
An admin panel triggers rare/slow events on demand: spawning, events, state changes, unlocks, time skips. Rule: **if a feature is slow or rare to reach in normal play, it needs an admin trigger** so it can be tested. Untestable features are where AI code silently rots.

### 8. Performance budgets
Explicit numeric budgets the AI must stay within: frame time, draw calls, entity counts, page weight, load time. Checked in the job/test loop, not by vibes. Agents optimize for "works," so the constraint must be stated and measured.

### 9. Bot players
Automated bots play continuously through the same systems real players use: movement, quests, combat, gathering, checkout flows. Findings (stuck paths, broken interactions, runtime errors) feed back as fix jobs. A living product needs playtesting at a scale one person can't do.

### 10. Prove reuse with a second game
Load a different content set onto the same engine + editor. New game = new data, same systems. This is the test that the engine isn't secretly hardcoded to game one. For client work: second client/site on the same engine proves it.

## Applying it to existing projects

1. Inventory the one-off code: every hardcoded entity, level, page, offer.
2. Extract schemas per content type; move entities into data files; keep behavior in generic systems.
3. Build the smallest editor that edits that data visually. Ship it before new content.
4. Add admin triggers for anything rare, budgets for anything heavy, a bot/sim test for the core loop.
5. Only then add content, as data, in lanes.

## Red flags

- "Just hardcode this one quest/item/page for now" (it becomes the pattern)
- Content changes that require code edits and redeploys
- Spatial tweaks done by prompt instead of editor
- Features nobody can reach to test
- Performance discussed without numbers
- Parallel agents editing the same files
