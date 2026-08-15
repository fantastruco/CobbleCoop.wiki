# Battle Presets

Presets save a battle setup so it can be reused later.

## What a preset stores

- One Trainer or Two Trainers mode
- Team size
- Every selected handicap and randomizer mode

It does not store the invited Player or selected NPC Trainers.

## Use presets

1. Open the normal battle setup.
2. Press **Presets**.
3. Enter a name and press **Save Current**.
4. Select a saved preset later to apply it.

Other buttons:

- **Use Last Setup:** restores the last setup accepted by a server.
- **Clear:** restores the current server defaults.
- **Delete:** removes one preset after confirmation.

## Storage and limits

- Up to 12 presets
- Names up to 32 characters
- One readable TOML file per preset
- Stored under `config/cobblecoop/presets/`
- Stored on the Player's computer, not in the world

A server validates the preset before accepting it. If the server disabled an
option or removed one of its values, CobbleCoop shows the rejected field. A
preset never bypasses server rules.
