# Bug: claude.ai `/` skill menu doesn't match the skills that load

This repo is both the bug report and a minimal plugin marketplace that reproduces it.

Filed as [anthropics/claude-code#114427](https://github.com/anthropics/claude-code/issues/114427).

## Summary

On several Claude platforms the slash-skills-menu is broken for plugin skills. It shows skills that can't be run, hides skills that can, or both.

The skill **loader** is consistent across every platform tested, including Claude Code. A skill loads if it is:

- [1] located at `skills/<name>/SKILL.md` (referred to as depth 1); or
- [2] named in the `skills` array of `.claude-plugin/plugin.json`.

The **menu** behaves differently on each Claude platform:

- **Chat (claude.ai web and Desktop):** shows every `SKILL.md` anywhere under `skills/`, at any depth, ignoring `plugin.json`. So it offers nested skills that fail with "no skill by that name is installed", and hides loadable skills outside `skills/`.
- **Cowork:** offers only skills that load, but also hides loadable skills outside `skills/`.
- **Mobile app:** shows no plugin skills at all, though they load when typed by name.
- **Claude Code:** the only one where the menu matches the loader.

## Summary table

**Loads** = the skill loads and runs when invoked.<br>
**Menu** = the skill is offered when typing `/`.<br>
On a correct platform, each Loads/Menu pair matches.

| Platform | depth1:<br>Loads | depth1:<br>Menu | depth2–3:<br>Loads | depth2–3:<br>Menu | outside:<br>Loads | outside:<br>Menu |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| Claude Code | ✅ | ✅ | ❌ | ❌ | ✅ | ✅ |
| Cowork | ✅ | ✅ | ❌ | ❌ | ✅ | ❌ † |
| Chat (claude.ai web and Desktop) | ✅ | ✅ | ❌ | ✅ ⚠️ | ✅ | ❌ |
| Mobile app | ✅ | ❌ | ❌ | ❌ | ✅ | ❌ |

† Offered correctly in a re-test just before submitting; see the note under Cowork.

`claude plugin validate .` on this repo also reports only `skill-menu-probes:probe-depth1` and `skill-menu-probes:probe-outside` as the plugin's skills, which agrees with the loader.

## The probe plugin

One plugin, `skill-menu-probes`, with four probe skills. All have `disable-model-invocation: true`, so they only run when typed. A probe that loads replies with one fixed line, `PROBE OK: <name> (skill-menu-probes, <path>)`, and uses no tools.

| Probe | Path | In `plugin.json` `skills` | Should load and show in menu |
|---|---|---|---|
| probe-depth1 | `skills/probe-depth1/` | no | yes [1] |
| probe-depth2 | `skills/d2/probe-depth2/` | no | no |
| probe-depth3 | `skills/d2/d3/probe-depth3/` | no | no |
| probe-outside | `outside/probe-outside/` | yes | yes [2] |

## Steps to reproduce

### Common setup: add the marketplace to your Claude account

Plugins added to a Claude account reach every platform: Chat, Cowork and the mobile app directly, and Claude Code (v2.1.273 or later, signed in with the same account) as `skill-menu-probes@synced`.

1. Open the **Plugins** page: go to `https://claude.ai/plugins`, or in a chat click **+** in the message box → **Plugins** → **Add or manage plugins**.
2. Click **Add → Add marketplace**, enter `bencoman/claude-skill-menu-bug-report`, and click **Sync**.
3. Add the **skill-menu-probes** plugin from the marketplace.
4. Open **Add → Manage marketplaces** and confirm the marketplace shows a **Synced commit**. Open the plugin's page and confirm its version is `1.0.2`.
5. Wait a minute or so before testing. Right after a sync, the menu and loading can lag behind.

### Chat (claude.ai web and Desktop Chat tab)

1. Start a new chat.
2. Type `/probe` (don't send). Note which probes the menu shows.
3. Pick `probe-depth1` from the menu and send it. It replies `PROBE OK: probe-depth1 (skill-menu-probes, skills/probe-depth1)`.
4. Pick `probe-depth2` from the menu and send it, then `probe-depth3`. Each gets "no skill by that name is installed in this session".
5. Type `/skill-menu-probes:probe-outside` by hand (the menu doesn't offer it) and send it. It replies `PROBE OK: probe-outside (skill-menu-probes, outside/probe-outside)`.

**Expected:** the menu offers `probe-depth1` and `probe-outside` only.<br>
**Actual:** the menu offers `probe-depth1` to `probe-depth3`, two of which can't run, and doesn't offer `probe-outside`, which can.

### Cowork (Desktop app, Cowork tab)

1. Start a new Cowork task.
2. Type `/probe` (don't send). Note which probes the menu shows.
3. Send `/probe-depth1`. It replies `PROBE OK: probe-depth1 …`.
4. Send `/probe-depth2`. It isn't installed.
5. Send `/skill-menu-probes:probe-outside`. It replies `PROBE OK: probe-outside …`.

**Expected:** the menu offers `probe-depth1` and `probe-outside`.<br>
**Actual:** the menu offers only `probe-depth1`. `probe-outside` runs but isn't offered.

> **Note:** in a re-test just before submitting (2026-12-06 22:50 AWST, plugin 1.0.2), the Cowork menu offered both `probe-depth1` and `probe-outside`, matching the loader. The Cowork part of this bug may have been fixed in the meantime.

### Mobile app

1. Force-close and reopen the Claude app, then start a new chat.
2. Type `/probe`, then `/skill-menu` (don't send). Note what the menu shows: no plugin skills appear, only standalone skills such as `deep-research`.
3. Send `/probe-depth1`. It replies `PROBE OK: probe-depth1 …`.
4. Send `/probe-depth2`. It isn't installed.
5. Send `/probe-outside`. It replies `PROBE OK: probe-outside …`.

**Expected:** the menu offers `probe-depth1` and `probe-outside`.<br>
**Actual:** the menu offers no plugin skills at all, though the loadable ones run when typed.

### Claude Code (control: works correctly)

1. Start `claude`, signed in with the same account. Wait for the background sync; if you see "Plugins changed", run `/reload-plugins`.
2. Type `/skill-menu-probes:probe` (don't send).
3. Optionally, `/exit` and run `claude plugin list`: the plugin shows as `skill-menu-probes@synced`, version `1.0.2`.

**Expected:** the menu offers `probe-depth1` and `probe-outside`.<br>
**Actual:** as expected. The menu matches what loads.

## Impact

Plugins with a nested layout, such as [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/<bucket>/<name>/`), have their beta and miscellaneous skills (not in `plugin.json`) shown in the claude.ai Chat menu, where they fail when chosen. A plugin that keeps a loadable skill outside `skills/` can't offer it from the menu on any claude.ai platform.

## Environment

- claude.ai web, Claude Desktop (Windows) Chat and Cowork tabs, Claude mobile app; Max plan; personal marketplace (not organization sync)
- Claude Code 2.1.332 / 2.1.337 on Windows
- Tested 2026-12-06 (AWST)
