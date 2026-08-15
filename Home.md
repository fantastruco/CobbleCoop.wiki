# CobbleCoop Wiki

This is the quick configuration guide for CobbleCoop 1.5.0.

## Start here

- [[Installation and First Battle|Installation]]
- [[Configuration Files|Configuration]]
- [[Handicaps and Randomizers|Handicaps]]
- [[Battle Presets|Battle-Presets]]
- [[Reward System|Rewards]]
- [[Editing Rewards|Editing-Rewards-(Datapack)]]
- [[Commands and Debug|Commands-and-Debug]]
- [[Compatibility and Troubleshooting|Compatibility-and-Troubleshooting]]

## Quick first battle

1. Install CobbleCoop and its required mods on the server and every Player.
2. Sneak + Right Click a valid RCT Trainer.
3. Choose **One Trainer (2 vs 1)** or **Two Trainers (2 vs 2)**.
4. Choose 3 or 6 Pokemon for each Player.
5. Select the battle rules and invite a nearby Player.
6. Both Players choose their Pokemon and confirm.

The setup menu does not expire while the host is reading the rules. The invite
timer starts only after an invitation is sent.

## Which file do I need?

| You want to change | Use |
| --- | --- |
| How your menu opens | `cobblecoop-client.toml` |
| Server ranges, timers, ally rules or allowed handicaps | `cobblecoop-server.toml` |
| Reward chances, pity, EXP or anti-farm rules | `rewards/rewards.toml` |
| Items found inside Reward Bags | A reward datapack |
| A reusable personal battle setup | The Presets button ingame |

Do not edit `metadata.schemaVersion`. CobbleCoop manages that value when the
configuration format changes.
