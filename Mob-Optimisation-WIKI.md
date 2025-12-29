Mob Optimisation is a lightweight Spigot/Paper plugin designed to restore natural mob behaviours even when their AI has been disabled by other optimisation plugins.

Many servers disable mob AI to reduce lag — but this also prevents essential vanilla mechanics from working. This plugin brings those mechanics back without re‑enabling full AI, allowing your server to stay optimised while still feeling alive and functional.


When AI is disabled, many mobs stop performing their natural “restock” actions.
Mob Optimisation restores these behaviours safely and efficiently:

✔ Sheep
Regrow wool after being sheared

Works even if AI is disabled

No pathfinding or movement required

✔ Villagers
Restock trades

Behave like normal villagers without the CPU cost of full AI

✔ Bees
Produce honey

Fill hives/nests

Continue their natural cycle without flying or pathfinding

Each behaviour is handled by a low‑impact scheduled task, not by re‑enabling AI.



The plugin includes a simple but powerful config.yml that lets you control:

Which mob types have restocking enabled

How often each mob type restocks (in seconds)

A per‑mob delay offset so cycles don’t all fire at once


Mob Optimisation works alongside:

Paper’s built‑in AI toggles

Purpur’s AI‑freezing features

Plugins that disable AI (e.g., FarmControl, MobFarmManager, etc.)

Any plugin that prevents mob movement or pathfinding

No conflicts, no overrides — just restored behaviour.
