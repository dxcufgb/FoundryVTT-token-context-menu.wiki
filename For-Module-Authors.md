# For module authors

There are two ways to get an entry into the menu:

- **A Token HUD button** (below): the menu is built from the Token HUD itself, so a button you add there shows up in the menu by itself and still gets the clicks. Only on tokens the user owns.
- **The entries hook** ([further down](#adding-entries-with-the-hook)): push an entry from code. It also reaches the players' menu on tokens they don't own, which has no HUD.

```js
Hooks.on("renderTokenHUD", (hud, html) => {
  const button = document.createElement("button");
  button.type = "button";
  button.className = "control-icon";              // must be a .control-icon in one of the HUD's .col columns
  button.dataset.tooltip = "Light a torch";       // the menu entry's text
  button.innerHTML = '<i class="fa-solid fa-fire"></i>';
  button.addEventListener("click", () => { /* … */ });
  button.addEventListener("contextmenu", () => { /* right-click on the menu entry */ });
  html.querySelector(".col.right")?.append(button);
});
```

## How a button becomes an entry

- **Text:** the button's `data-tooltip-text`, else `data-tooltip` (localization keys work), `aria-label`, `title`, `alt`, its own text, or its `data-action` ("toggleTorch" → "Toggle Torch").
- **Icon:** a copy of the `img`, `svg` or `i` inside the button (or its own `fa-` classes).
- **Clicks:** the original button stays in the HUD, only hidden, and the menu dispatches `click` (left-click) or `contextmenu` (right-click) on it. Use those events (or the HUD's `data-action` handlers), not hover.
- **State:** the `active` class on the button highlights the entry; toggle it and the menu follows. A button with the `hidden` attribute or `style.display = "none"` gets no entry.
- **Sub-menus:** a button with `data-palette="key"` opens the HUD element `.palette[data-palette="key"]` as a sub-menu. Its items are the `[data-action]`, `[data-status-id]`, `.effect-control` and `.control-icon` elements in it; items with `data-status-id` are toggled with `actor.toggleStatusEffect(id, { overlay })` instead of clicked. More than 12 items get a filter box.
- **Timing:** buttons added or removed after the HUD rendered are picked up too (the menu watches the columns).
- Entries come in the order of the HUD's buttons, followed by the entries for the [optional modules](Optional-Modules), then those added through the hook. The players' menu on tokens they don't own shows no HUD buttons.

## Adding entries with the hook

From version 1.3.0 the menu calls the hook `dxcufgbs-token-context-menu.entries` each time it is built. Push your entries into the list:

```js
Hooks.on("dxcufgbs-token-context-menu.entries", (token, entries, { guest, selected }) => {
  if (!token.document.getFlag("my-module", "torch")) return;
  entries.push({
    label: "Pick up the Torch",          // the entry's text (localize it yourself)
    icon: "fa-solid fa-hand",            // a Font Awesome class; default fa-solid fa-hand
    run: async () => { /* … */ }         // called on click; may be async
  });
});
```

- **`token`:** the right-clicked `Token` (the placeable; its document is `token.document`).
- **`guest`:** `true` in the players' menu on a token the user doesn't own. That menu shows nothing else of the token, so check what the player may do before you add an entry there.
- **`selected`:** the `TokenDocument`s the user had selected *before* right-clicking (right-clicking selects the clicked token and drops the others). Use it to decide which of the user's tokens acts.
- An entry needs a `label` and a `run` function, or it is left out.
- **Players' menu:** a player right-clicking a token they don't own gets the menu when any entry is added for it, even with no token of their own on the scene (Follow and Ride still need one).
- **One entry at a time:** an entry whose `label` or `icon` throws is left out; the others still show.
- **Failures:** an error in your hook or in `run` is logged and shown as a notification; it never breaks the menu.
- **Example:** Dxcufgb's Combat Suite adds **Pick up the Torch** (or Candle, Lamp, …) on a light that was set down, an actor-less token no player owns.
## What it uses from the optional modules

Changing these breaks the entries:

- Dxcufgb's lively tokens (`dxcufgbs-lively-tokens`): `api.open()`, its `playersCanUse` setting, and it hides its `.dxlt-hud` button.
- Dxcufgb's damage dice trails (`dxcufgbs-dice-trails`): `api.open()`.
- Dxcufgb's token follower (`dxcufgbs-token-follower`): `api.follow(follower, leader)`, `api.stop(follower)` (token documents) and the token flag `flags["dxcufgbs-token-follower"].leader` (`{ tokenId, sceneId, name }`).
- Rideable (`Rideable`): `api.RideableFlags.isRiddenby(mount, rider)` (and `api.RideableFlags.TokenisRideable` must exist), `game.Rideable.ToggleMount(riders, mount)`, the token flag `flags.Rideable.issetRideableFlag`, in PF2e its `RideableTag` setting, and it hides Rideable's `[data-action="mount"]` button.
