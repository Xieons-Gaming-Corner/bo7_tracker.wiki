Welcome to the bo7_tracker wiki!
# XGC's Black Ops 7 Tracker App

Welcome to the wiki for XGC's Black Ops 7 Tracker App—a free, mobile-friendly community checklist from Xieon’s Gaming Corner.

Use it to track Wrestling Belt weapon requirements, relic unlocks, and earnable operator rewards while you play.

## 🚀 Open the App

[Launch XGC's Black Ops 7 Tracker App](https://xieons-gaming-corner.github.io/wrestling-belt-tracker/)

No account or application download is required.

## 📚 Tracker Modes

### 🏆 Relic Belt Tracker

Track the 18 weapon requirements for the Wrestling Belt relic.

- Each weapon includes its location.
- Expand an entry for additional instructions.
- Check off weapons after completing their required qualifying kills.
- Use the progress bar to follow your run.

Completing the weapon checklist does not automatically unlock the Wrestling Belt. You must also complete its in-game trial.

The trial guide is available under:

`All Relics Tracker → Totenreich → Wrestling Belt`

### 💎 All Relics Tracker

Track the 30 relic unlocks across five maps.

| Map | Relics |
|-----|--------|
| Ashes of the Damned | 9 |
| Astra Malorum | 6 |
| Paradox Junction | 3 |
| Totenreich | 6 |
| Kowakujo | 6 |
| Total | 30 |

Expand a relic to view its:

- Equipped effect.
- Prerequisites.
- Portal-opening instructions.
- Trial objective and modifiers.
- Preparation and strategy.
- Warnings and verification notes.
- Reference walkthroughs.

Relic artwork appears where available. Portal badges identify Grim, Sinister, and Wicked difficulty.

> Check off a relic only after completing its trial and receiving the unlock. Opening the portal does not count as completion.

### 🎭 Operator Skins Tracker

Track earnable skins and The Warden operator unlock.

Categories include:

- BO6 Carry-Forward.
- Endgame — No Fear.
- Rex Infernus.
- Directed Mode.
- Glitch Boss rewards.
- Prestige.

The latest operator data file also includes eight Restored skins under Standard Mode EE.

| Operator | Standard Mode Main Quest |
|----------|--------------------------|
| Takeo | Kowakujo |
| Carver | Kowakujo |
| Maya | Ashes of the Damned |
| Dempsey | Ashes of the Damned |
| Weaver | Totenreich |
| Richtofen | Totenreich |
| Nikolai | Astra Malorum |
| Grey | Astra Malorum |

With these entries included, the operator data contains 55 unlocks: 54 skins plus The Warden operator.

> Deployment note: The current application embeds its checklist data in `index.html`. Updating `operator-unlocks.json` alone does not update the live app. The Standard Mode EE entries appear on the website only after they are incorporated into the application and deployed.

## ✅ Basic Usage

1. Open the app.
2. Select a tracker mode.
3. Expand an entry to read its instructions.
4. Check the completion box when its requirement is met.
5. Follow the completion count and progress bar.

Opening a guide does not change its completion status.

### Filters

- Show remaining only hides completed entries.
- Map filters narrow the relic list.
- Operator and category filters narrow the skin list.

Filters change which entries are visible, not the overall progress total.

### Switching Modes

Each tracker keeps separate completion progress during the current page session.

Switching modes preserves checkboxes, expanded guides, and filter selections.

### Resetting Progress

Select “Reset this tracker” and confirm.

This clears completion in the selected mode, including entries hidden by filters. The other trackers remain unchanged.

## ⏱️ Progress Is Temporary

**Progress is session-only.**

- Refreshing the page clears all checklists.
- Separate pages have independent progress.
- Progress does not sync across devices, tabs, or Discord.
- There is no account-based saving or recovery.
- Returning through the browser’s back/forward cache resets the checklists.

Keep the app open during your run. Take a screenshot before leaving if you want a record.

## ⚠️ Wrestling Belt Kill Precautions

For the safest weapon-counting attempt, prioritize direct kills with the weapon you are tracking.

Ammo Mods, Wisp Tea, Elemental Pop, and Electric Cherry can cause separate damage or kills that make your apparent weapon count unreliable.

If another effect finishes an enemy, earn additional direct weapon kills before moving on.

These are precautions against kill-count confusion—not a claim that purchasing a perk automatically fails the challenge.

Other relic trials may specifically require elemental damage, traps, Field Upgrades, or scorestreaks. Follow that trial’s rules.

## 📖 Guide Limitations

The app is a manual community reference, not an automatic game tracker.

- It does not verify kills, loadouts, quest completion, or rewards.
- Skin requirements are based on the supplied community checklist.
- Unconfirmed trial details and source disagreements are marked.
- Enemy compositions may vary.
- Some portal puzzles require linked walkthroughs for exact locations or cues.
- Game updates may change requirements or behavior.

Follow in-game instructions when they differ from an unverified guide detail.

## 🖼️ Artwork

Relic images are loaded from:

~~~text
assets/relics/relic_<name>.webp
assets/relics/relic_<name>.png
~~~

Portal images are loaded from:

~~~text
assets/portals/grim.png
assets/portals/sinister.png
assets/portals/wicked.png
~~~

Unavailable artwork is hidden without disabling the checklist or guide.

Operator skin pictures have not been added.

## ❓ Troubleshooting

### The latest update is missing

Wait for deployment to finish, then hard-refresh the page with `Ctrl + Shift + R`.

Check the build label in the footer to identify the version being displayed.

### An entry is missing

Disable “Show remaining only” and clear any map, operator, or category filters.

### An image is missing

Check that the file exists in the correct asset folder and matches the expected filename, capitalization, and extension.

### My progress disappeared

Progress is temporary and resets when the page reloads. It cannot be recovered by the app.

### I updated the JSON, but the website did not change

The application currently embeds its data in `index.html`. The JSON file is a separate data export unless the app is changed to load it.

## 💬 Support & Community

Report incorrect requirements, outdated trial details, missing artwork, or bugs through Discord.

Include the affected entry, what happened, and a screenshot or browser-console error when possible.

[Join Xieon’s Gaming Corner on Discord](https://discord.gg/Xieon)

---

An unofficial community tool from Xieon’s Gaming Corner. Not affiliated with or endorsed by Activision.