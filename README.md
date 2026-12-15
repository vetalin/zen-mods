# Better CtrlTab for Zen

This fork includes [Nathan Jansen’s fix](https://github.com/psu/zen-mods/pull/38)
for Pontus Sundén’s Better CtrlTab Panel and standalone CSS defaults.

1. In Zen, open `about:support` and locate your profile folder.
2. Copy the entire `better-ctrl-tab` directory into the profile’s `chrome` directory.
3. Add `@import url("better-ctrl-tab/standalone.css");` before any rules in `chrome/userChrome.css`.
4. Enable `toolkit.legacyUserProfileCustomizations.stylesheets` and
   `browser.ctrlTab.sortByRecentlyUsed` in `about:config`. Disable the old mod.
5. Restart Zen. With three or more tabs open, hold Ctrl and tap Tab.
   Release Ctrl to switch. Remove the import and restart to uninstall.

Customize the variables in standalone.css or override them after the import.
The original project documentation follows.

---

# Zen Browser Mods

Some mods for the Zen Browser. 

## Installation 

> ⚠️ **The Zen Browser Mods repository is archived.**

Install the mods with [Sine](https://github.com/CosmoCreeper/Sine#%EF%B8%8F-installation). 

1. Install Sine
2. Get the URL for the relevant folder, for example `psu/zen-mods/tree/main/better-ctrl-tab`. 
3. Paste it into Sine where it says _"Install locally from repo"_
4. Better CtrlTab only: enable the CtrlTab feature in Zen. 

<br>

## Better CtrlTab Panel

Re-style and add customization options for the CtrlTab panel.

The CtrlTab panel **is off by default**. This mod requires you to first enable it in Zen's settings. 

⤓ Install with `psu/zen-mods/tree/main/better-ctrl-tab`

Use the preference "Zoom" to adjust panel size and avoid clipping.

![screenshot](./better-ctrl-tab/better-ctrltab-panel.png)]

<br>

## Right Side Glance Buttons

Move the _at a glance_ buttons to the right side of the window.

⤓ Install with `psu/zen-mods/tree/main/glance-buttons-right`

![screenshot](./glance-buttons-right/glance-buttons-right.png)

<br>

---

Pontus Sundén, 2026 - [hi@pontus.cc](mailto:hi@pontus.cc)
