Mob Optimisation is a lightweight Spigot/Paper plugin designed to restore natural mob behaviours even when their AI has been disabled by other optimisation plugins.

Many servers disable mob AI to reduce lag — but this also prevents essential vanilla mechanics from working. This plugin brings those mechanics back without re‑enabling full AI, allowing your server to stay optimised while still feeling alive and functional.


When AI is disabled, many mobs stop performing their natural “restock” actions.
Mob Optimisation restores these behaviours safely and efficiently:

Sheep:
Regrow wool after being sheared

Villagers:
Restock trades

Bees:
Produce honey and refill their "home" beehive.


Each behaviour is handled by a low‑impact scheduled task, not by re‑enabling AI.

The plugin includes a simple but powerful configuration file that lets you control:

Which mob types have restocking enabled:



How often each mob type restocks (in seconds):



A per‑mob delay offset so cycles don’t all fire at once (in seconds):


Mob Optimisation works alongside:

Paper’s built‑in AI toggles

Purpur’s AI‑freezing features

Plugins that disable AI (e.g., FarmControl)

Any plugin that prevents mob movement or pathfinding

No conflicts, no overrides. Just restored behaviour.
