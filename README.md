# Bug: claude.ai `/` skill menu doesn't match the skills that load

This repo is both the bug report and a minimal plugin marketplace that reproduces it.

## Summary

On several Claude platforms (claude.ai Chat on web and Desktop, Cowork, and the mobile app) the `/` skill menu is broken for plugin skills. It lists skills that can't be run, hides skills that can, or both.

The skill **loader** is consistent across every platform tested, including Claude Code. A plugin skill loads only if it is:

- listed in `.claude-plugin/plugin.json` `skills`, or
- located directly at `skills/<name>/SKILL.md`.

The **menu** follows different rules on each claude.ai platform:

- **claude.ai Chat (web and Desktop):** lists every `SKILL.md` anywhere under `skills/`, at any depth, ignoring `plugin.json`. So it offers nested skills that fail with "no skill by that name is installed", and hides listed skills outside `skills/`.
- **Cowork:** offers only skills that load, but also hides listed skills outside `skills/`.
- **Mobile app:** lists no plugin skills at all, though they load when typed by name.

Only Claude Code's menu matches its loader.

## Results

| Platform | Runs: depth1 | Runs: depth2–6 | Runs: outside | Menu: depth1 | Menu: depth2–6 | Menu: outside |
|---|---|---|---|---|---|---|
| Claude Code | ✅ | ❌ | ✅ | ✅ | ❌ | ✅ |
| Cowork | ✅ | ❌ | ✅ | ✅ | ❌ | ❌ |
| claude.ai Chat (web / Desktop) | ✅ | ❌ | ✅ | ✅ | ✅ ⚠️ | ❌ |
| Mobile app | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ |

**Runs** = the skill loads when invoked. **Menu** = the skill is offered when typing `/`. On a correct platform the two halves of each row match.

`claude plugin validate .` on this repo also reports only `skill-menu-probes:probe-depth1` and `skill-menu-probes:probe-outside` as the plugin's skills, which agrees with the loader.

## The probe plugin

One plugin, `skill-menu-probes`, with six do-nothing probe skills. All have `disable-model-invocation: true`, so they only run when typed.

| Probe | Path | Listed in `plugin.json` | Should load |
|---|---|---|---|
| probe-depth1 | `skills/probe-depth1/` | no | yes (directly under `skills/`) |
| probe-depth2 | `skills/nest/probe-depth2/` | no | no |
| probe-depth3 | `skills/nest/deep/probe-depth3/` | no | no |
| probe-depth4 | `skills/nest/deep/d4/probe-depth4/` | no | no |
| probe-depth6 | `skills/nest/deep/d4/d5/d6/probe-depth6/` | no | no |
| probe-outside | `probes/probe-outside/` | yes | yes (listed) |

## Steps to reproduce

### Common setup: add the marketplace to your claude.ai account

Used by claude.ai Chat, Cowork and the mobile app, which all read plugins from the account.

1. On claude.ai or in the Claude Desktop app, go to **Customize → Plugins**.
2. Click **Add → Add marketplace**, enter `bencoman/claude-skill-menu-bug-report`, and click **Sync**.
3. Add the **skill-menu-probes** plugin from the marketplace.
4. Open **Add → Manage marketplaces** and confirm the marketplace shows a **Synced commit**. Open the plugin's page and confirm its version is `1.0.0`.
5. Wait a minute or so before testing. Right after a sync, the menu and loading can lag behind.

### claude.ai Chat (web and Desktop Chat tab)

1. Start a new chat.
2. Type `/probe` (don't send). Note which probes the menu lists.
3. Pick `probe-depth1` from the menu and send it. It runs.
4. Pick `probe-depth2` from the menu and send it. Repeat for `probe-depth3` and `probe-depth4`. Each gets "no skill by that name is installed in this session".
5. Type `/skill-menu-probes:probe-outside` by hand (it isn't offered) and send it. It runs.

**Expected:** the menu offers `probe-depth1` and `probe-outside` only.
**Actual:** the menu offers `probe-depth1` to `probe-depth6`, four of which can't run, and doesn't offer `probe-outside`, which can.

### Cowork (Desktop app, Cowork tab)

1. Start a new Cowork task.
2. Type `/probe` (don't send). Note which probes the menu lists.
3. Send `/probe-depth1`. It runs.
4. Send `/probe-depth2`. It isn't installed.
5. Send `/skill-menu-probes:probe-outside`. It runs.

**Expected:** the menu offers `probe-depth1` and `probe-outside`.
**Actual:** the menu offers only `probe-depth1`. `probe-outside` runs but isn't offered.

### Mobile app

1. Force-close and reopen the Claude app, then start a new chat.
2. Type `/probe`, then `/skill-menu`. Note what the menu lists: no plugin skills appear (only standalone skills such as `deep-research`).
3. Send `/probe-depth1`. It runs.
4. Send `/probe-depth2`. It isn't installed.
5. Send `/probe-outside`. It runs.

**Expected:** the menu offers `probe-depth1` and `probe-outside`.
**Actual:** the menu offers no plugin skills at all, though the loadable ones run when typed.

### Claude Code (control: works correctly)

Either rely on the account sync (the plugin arrives as `skill-menu-probes@synced`), or install it directly:

```
claude plugin marketplace add bencoman/claude-skill-menu-bug-report
claude plugin install skill-menu-probes@claude-skill-menu-bug-report
```

1. Start `claude`. If you see "Plugins changed", run `/reload-plugins`.
2. Type `/skill-menu-probes:probe` (don't send).

**Result:** the menu offers exactly `probe-depth1` and `probe-outside`, matching what loads.

## Impact

Plugins with a nested layout, such as [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/<bucket>/<name>/`), expose their unlisted beta and miscellaneous skills in the claude.ai Chat menu, where they fail when chosen. A plugin that keeps a listed skill outside `skills/` can't offer it from the menu on any claude.ai platform.

## Environment

- claude.ai web, Claude Desktop (Windows) Chat and Cowork tabs, Claude mobile app; Max plan; personal marketplace (not organization sync)
- Claude Code 2.1.332 / 2.1.337 on Windows
- Tested 2026-12-06, first with identical probes in [bencoman/mattpocock-skills @ be194f7](https://github.com/bencoman/mattpocock-skills/tree/be194f765c34fb5a34d4be69ba28449392ef79a8), then with this repo
